# Bash 启动模式与 SSH 远程执行环境

> **Author:** 王有政<br>
> **日期:** 2026-12-16<br>
> **适用范围:** Linux 上的 GNU Bash 与 OpenSSH。以 CentOS 7.9 和 Ubuntu Server 为例。<br>
> **文档定位:** 解释同一账号在终端和自动化部署中为何得到不同的环境，并提供不启动业务服务的验证方法。

---

## 目录

1. [Bash 的四种启动模式](#1-bash-的四种启动模式)
2. [启动文件的读取顺序](#2-启动文件的读取顺序)
3. [环境变量与工作目录如何继承](#3-环境变量与工作目录如何继承)
4. [SSH 登录与 Bash 登录模式](#4-ssh-登录与-bash-登录模式)
5. [先加载环境再切换目录](#5-先加载环境再切换目录)
6. [CentOS 与 Ubuntu 的实际差异](#6-centos-与-ubuntu-的实际差异)
7. [逐步排查远程命令找不到 Java](#7-逐步排查远程命令找不到-java)

## 1. Bash 的四种启动模式

在终端执行 `java -version` 正常，换成 `ssh app-host 'java -version'` 却找不到命令。即使是同一台机器、同一账号，这两次执行也可能读取了不同的启动文件。先区分两个问题：

- **是否为登录式（login）？** Bash 是否按用户刚登录时的规则读取登录配置。它不表示用户是否通过了身份认证。
- **是否为交互式（interactive）？** Bash 是否按人机交互方式运行，例如显示提示符、处理命令历史。它不决定是否读取登录配置。

两个条件相互独立。下表以在已有终端中执行 Bash 为例：

| 登录式 | 交互式 | 示例 | 常见用途 |
|---|---|---|---|
| 是 | 是 | `bash -il` | 在终端中重新进入登录环境 |
| 否 | 是 | `bash -i` | 在现有终端中打开一个子 Shell |
| 是 | 否 | `bash -lc 'java -version'` | 自动化命令需要登录环境 |
| 否 | 否 | `bash -c 'java -version'` 或 `bash service.sh start` | 使用继承的环境执行命令或脚本 |

`-l` 等同于 `--login`，`-i` 强制交互，`-c` 表示下一个参数是命令字符串。`-c` 不是“非登录”的意思。`bash -l service.sh start` 也可以是非交互式登录 Shell，只是 Bash 直接读取脚本文件，而不是解析 `-c` 后的字符串。

**检查当前 Bash，直接粘贴下面两行，不要另存成脚本再运行。** 否则测到的是执行脚本的新 Bash。

```bash
if shopt -q login_shell; then echo 'login=yes'; else echo 'login=no'; fi
case $- in *i*) echo 'interactive=yes' ;; *) echo 'interactive=no' ;; esac
```

`$-` 中的 `i` 表示交互式。`$SHELL` 通常记录账号配置的登录程序，不能证明当前进程是 Bash，更不能证明它处于登录模式。

登录模式本身不会重新认证、切换用户或提高权限。它主要影响启动和退出时运行哪些脚本。例如交互式登录 Bash 退出时会读取存在的 `~/.bash_logout`。

## 2. 启动文件的读取顺序

以下讨论以 `bash` 名称启动的普通 Bash，不包括 `sh` 兼容模式、POSIX 模式或特殊权限模式。

| 启动方式 | Bash 通常读取的文件 |
|---|---|
| 登录式，包括显式 `bash -l` | 先读 `/etc/profile`，再依次查找 `~/.bash_profile`、`~/.bash_login`、`~/.profile`，只读第一个存在且可读的文件 |
| 交互式非登录 | 读取 `~/.bashrc`；部分发行版还会读取系统级 Bash 配置 |
| 普通非交互式脚本或 `bash -c` | 不主动读 `/etc/profile`；若设置了 `BASH_ENV`，通常会读取它指定的文件 |
| 由 SSH 服务端启动的非交互式 Bash | Bash 检测到远程命令时可能读取 `~/.bashrc`。是否继续加载其他文件，要看实际文件内容 |

这些规则可以叠加。例如非交互式 `bash -lc` 也要考虑 `BASH_ENV`。不要把普通 `bash -c` 与 SSH 启动的最外层 Bash 当成完全相同的场景。

### 谁负责读取 `/etc/profile.d/`？

Bash 认识 `/etc/profile`，但不会因为某个目录名叫 `profile.d` 就自动扫描它。通常是发行版提供的 `/etc/profile` 遍历 `/etc/profile.d/*.sh`。其他脚本也可以执行同样的逻辑。

同理，登录 Bash 读取了 `~/.bashrc`，可能只是因为 `~/.bash_profile` 或 `~/.profile` 里写了 `. ~/.bashrc`。新建 `~/.bash_profile` 还可能导致原来的 `~/.profile` 不再被自动读取。

### `/etc/environment` 是另一条路径

它通常由 PAM 的 `pam_env` 模块在建立会话时读取，不是 Bash 启动脚本。SSH 是否使用它取决于服务端和 PAM 配置。使用固定的 `NAME=value`，不要依赖 `export`、命令替换或 `$PATH` 的 Shell 展开。

没有一个文件能自动覆盖所有进程。systemd 系统服务应按服务配置 `Environment=` 或 `EnvironmentFile=`；容器使用容器自身的环境配置。修改宿主机登录配置不会回写到已运行的服务或容器。

## 3. 环境变量与工作目录如何继承

新进程通常从父进程继承**已导出的环境变量**和**当前工作目录**。工作目录是进程自身的状态，不是靠读取 `PWD` 字符串决定的。

```bash
(
    export DEMO_VALUE=parent
    cd / || exit 1
    bash -c 'export DEMO_VALUE=child; cd /tmp || exit 1; printf "child: %s %s\n" "$DEMO_VALUE" "$PWD"'
    printf 'parent: %s %s\n' "$DEMO_VALUE" "$PWD"
)
```

子 Bash 显示 `child: child /tmp`，父层仍显示 `parent: parent /`。括号让整个示例运行在子环境中，不改变当前终端目录。

- `. myenv.sh` 与 `source myenv.sh` 在当前 Bash 中执行，变量和 `cd` 会影响后续命令。
- `bash myenv.sh` 启动子 Bash，不能反向修改父进程的环境。
- 终端里执行 `source /etc/profile` 只影响该终端及其后续子进程。另一次 SSH 连接不会继承这个终端刚设置的变量。

### 为什么设置了 `JAVA_HOME` 仍然找不到 `java`？

`JAVA_HOME` 告诉使用它的程序 JDK 装在哪里。执行 `nohup java ...` 时，`nohup` 按 `PATH` 查找可执行文件，不会自动拼接 `$JAVA_HOME/bin/java`。Shell 别名也不能代替 `nohup` 需要的可执行文件。

### 重复加载是否会去重？

给 `JAVA_HOME` 重复赋同一个值通常无妨。每次执行 `PATH="$JAVA_HOME/bin:$PATH"` 都会再加一次目录。若同一配置既可能被 SSH 外层 Bash 读取，又可能被内层登录 Bash 读取，可在团队的 `/etc/profile.d/myenv.sh` 中按目录判断：

```bash
export JAVA_HOME=/data/module/jdk21
case ":${PATH:-}:" in
    *":$JAVA_HOME/bin:"*) ;;
    *) PATH="$JAVA_HOME/bin${PATH:+:$PATH}" ;;
esac
export PATH
```

这样不会再次添加已存在的目录，也不会调整已有目录的顺序。若机器安装了多个 JDK，仍须用 `type -P java` 确认实际优先命中的版本。重复执行含有 `cd`、输出、交互输入或启动进程的初始化脚本，则不只是路径重复的问题。

## 4. SSH 登录与 Bash 登录模式

**SSH 负责认证和建立远程会话；Bash 根据启动方式决定是否读取登录配置。** 一次 SSH 认证后可以启动多次登录式 Bash，无须再次输入密码。

假设远端账号的默认 Shell 是 Bash，且没有另外指定强制命令：

| 客户端命令 | 服务端通常如何执行 |
|---|---|
| 在终端执行 `ssh app-host` | 启动用户的登录 Shell，通常可交互 |
| `ssh app-host 'java -version'` | 用用户默认 Shell 的 `-c` 执行命令，通常非登录、非交互 |
| `ssh app-host 'bash -lc "java -version"'` | 外层 Shell 先处理远程命令，再显式启动登录式、非交互式 Bash |

`ssh -t` 请求分配伪终端，不等于 `bash -l`。不要为加载环境而强制分配终端，也不要用 `bash -i` 模拟人工操作。

### 哪台机器展开变量？

```bash
ssh app-host 'printf "%s\n" "$PATH"'
```

外层单引号让本机 Shell 保留 `$PATH`，由远端展开。若改成 `ssh app-host "echo $PATH"`，本机就会先替换变量，看到的可能是本机路径。需要区分外层和内层 Bash 时，可使用第 7 节的带引号 here-document。

## 5. 先加载环境再切换目录

假设运维工具在容器中，通过 SSH 让宿主机执行部署目录下的 `service.sh`。Java 运行在宿主机，应该检查宿主机执行脚本时的环境，而不是容器里有没有 JDK。

以下为**执行顺序示意**，`start` 会启动服务，排查时请使用第 7 节的只读命令。

```bash
ssh app-host 'bash -lc "cd /data/soft/java/test/mom-gateway && bash service.sh start"'
```

执行顺序：

1. SSH 完成认证，服务端启动外层 Shell 解释远程命令。
2. 外层 Shell 启动 `bash -lc`。内层 Bash 读取登录配置，获得 `PATH` 等变量。
3. 登录配置执行完毕，内层 Bash 才执行 `cd`。即使配置曾经切换目录，此处也会重新定位到部署目录。
4. 只有 `cd` 成功才执行 `bash service.sh start`，脚本继承该目录和已导出的环境。

为什么不写成 `cd /data/soft/java/test/mom-gateway && bash -l service.sh start`？因为这里的 `cd` 属于外层 Shell。内层 Bash **在它之后**才读取登录配置。如果配置又执行了 `cd /data`，内层 Bash 可能找不到相对路径 `service.sh`。父进程目录没有改变，改变的是要打开脚本的子进程目录。

示例使用固定路径。程序生成命令时，应先把目录、脚本名和每个参数分别作为一个 Shell 参数引用，再把整段命令作为 `bash -lc` 的单个参数引用。路径含空格或单引号时也要保持参数边界。

这种顺序解决的是登录配置和部署目录的先后关系，不保证登录配置一定成功。不要在自动化依赖的登录配置里等待输入、无条件退出或向标准输出写欢迎语。只检查进程是否存活的命令不必加载整个登录环境。

## 6. CentOS 与 Ubuntu 的实际差异

CentOS 和 Ubuntu 都是 Linux 发行版。这里的差异来自发行版提供的启动文件及账号配置，不是 Linux 内核规定两者必须有不同的行为。

### CentOS 7.9：非登录环境也加载了团队配置

在一台 CentOS 7.9 服务器上，直接执行 SSH 远程命令就能找到 `/data/module/jdk21/bin/java`。该账号的 `~/.bashrc` 包含：

```bash
if [ -f /etc/bashrc ]; then
    . /etc/bashrc
fi
```

`/etc/bashrc` 的相关逻辑如下，省略了无关内容：

```bash
if ! shopt -q login_shell; then
    for i in /etc/profile.d/*.sh; do
        if [ -r "$i" ]; then
            if [ "$PS1" ]; then
                . "$i"
            else
                . "$i" >/dev/null
            fi
        fi
    done
    unset i
fi
```

这解释了实际结果：SSH 外层 Bash 读取 `~/.bashrc` 后，`/etc/bashrc` 为非登录 Shell 补充加载了 `/etc/profile.d/myenv.sh`。`. "$i" >/dev/null` 只丢弃标准输出，**变量仍在当前 Shell 中生效**。

`! shopt -q login_shell` 只判断当前 Bash 是不是非登录式，不检查父进程是否加载过配置。循环也不负责去重。该文件另有 `pathmunge` 函数，可以在添加目录前检查 `PATH`，但只有显式调用它才有效。

### Ubuntu：读取了 `.bashrc` 也可能提前返回

Ubuntu 常见的系统级 Bash 配置是 `/etc/bash.bashrc`。用户 `~/.bashrc` 中常见以下判断：

```bash
case $- in
    *i*) ;;
      *) return ;;
esac
```

非交互式 Bash 到这里就返回，后面的配置不会执行。系统级脚本也可能用 `[ -z "$PS1" ] && return` 提前返回。需检查现场文件，不能只凭发行版名称认定执行了哪一行。

在实际对照中，Ubuntu 的普通 SSH 命令没有得到 JDK 路径，`/usr/bin/java` 也不存在；同一 SSH 目标执行 `bash -lc` 后找到了 `/data/module/jdk21/bin/java`，并输出 OpenJDK 21.0.11。这证明登录环境能提供 JDK，不等于所有 Ubuntu 都缺少这个路径。

不建议为修复一个应用直接复制另一发行版的整个 `/etc/bashrc`。这会改变其他账号或命令的初始化行为，还可能重复执行与 Java 无关的脚本。

## 7. 逐步排查远程命令找不到 Java

把 `app-host` 换成自动化实际使用的 SSH 目标，使用相同的执行账号和运行位置。若工具在容器内发起连接，宿主机上的同名 SSH 别名不一定指向同一个账号。以下命令不会启动业务服务。

### 7.1 检查 SSH 外层环境

```bash
ssh -n app-host 'id -un; hostname; printf "BASH=%s\nJAVA_HOME=%s\nPATH=%s\n" "${BASH_VERSION:-非Bash}" "${JAVA_HOME:-未设置}" "$PATH"; command -v java'
```

`-n` 让 SSH 不读取终端的标准输入，适合连续粘贴多条独立检查命令。若 SSH 认证失败，远程命令尚未执行，不能据此判断 Java 是否安装。

### 7.2 对比普通 Bash 和登录式 Bash

```bash
ssh -n app-host 'bash -c "type -P java && java -version"'
ssh -n app-host 'bash -lc "type -P java && java -version"'
```

| 普通 Bash | 登录式 Bash | 下一步 |
|---|---|---|
| 找不到 | 找到 | 检查登录配置从哪里加入 JDK 路径；按第 5 节安排执行顺序 |
| 找到 | 找到 | 对比版本、实际账号、脚本和 `instance.env` 是否改写 `PATH` |
| 找到 | 找不到 | 检查登录脚本是否覆盖路径或提前退出 |
| 找不到 | 找不到 | 核对实际安装目录、可执行权限和配置文件是否被读取 |

### 7.3 确认目录和脚本可读，不执行脚本

```bash
ssh app-host 'bash -ls' <<'BASH'
set -e
printf '登录初始化后的目录: %s\n' "$PWD"
cd /data/soft/java/test/mom-gateway
printf '实际部署目录: %s\n' "$PWD"
test -r ./service.sh || { echo 'service.sh 不存在或不可读' >&2; exit 1; }
type -P java && java -version
BASH
```

这里 `-s` 让 Bash 从标准输入读取命令，不能同时给 SSH 加 `-n`。`<<'BASH'` 保证本机不会提前展开 `$PWD`。此检查能验证登录后的目录切换、脚本可读性和 Java 版本，不能替代实际启动验收。

### 7.4 沿引用关系核对配置

在目标账号的 Bash 中执行：

```bash
grep -nE 'bashrc|profile\.d|login_shell|PS1|return' \
    /etc/profile /etc/bashrc /etc/bash.bashrc \
    ~/.bash_profile ~/.bash_login ~/.profile ~/.bashrc 2>/dev/null
grep -nE 'JAVA_HOME|jdk21' /etc/profile.d/*.sh /etc/environment 2>/dev/null
ls -l /usr/bin/java /usr/local/bin/java
```

不同发行版上的文件不一定都存在。先确认从哪个文件进入，再看 `return` 和条件判断是否会跳过目标行。只搜到 `JAVA_HOME` 定义并不能证明它在本次 SSH 会话里执行过。最终以同一调用方式下的实际路径和版本为准。

## 参考资料

- [GNU Bash：启动文件](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html)
- [GNU Bash：启动选项](https://www.gnu.org/software/bash/manual/html_node/Invoking-Bash.html)
- [GNU Bash：命令执行环境](https://www.gnu.org/software/bash/manual/html_node/Command-Execution-Environment.html)
- [OpenSSH：sshd 登录与命令执行](https://man.openbsd.org/sshd.8#LOGIN_PROCESS)
- [Linux PAM：pam_env](https://man7.org/linux/man-pages/man8/pam_env.8.html)
