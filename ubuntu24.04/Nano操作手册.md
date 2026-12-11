# Ubuntu 24.04 Nano 操作手册
> nano非常难用，迫不得已采用。否则优先安装vim。

## 1. 打开文件

编辑自己的文件用 `nano 文件名`。编辑系统配置时，先确认路径和权限；已有文件先备份。以下以 Nginx 的 sysctl 配置为例：

```bash
sudo nano /etc/sysctl.d/99-nginx.conf
```

如果提示 `nano: command not found`，可执行 `sudo apt install nano` 后再打开。

## 2. 常用快捷键

Nano 底部的 `^` 表示 `Ctrl`，`M-` 表示 `Alt`。例如 `^O` 是 `Ctrl+O`，`M-U` 是 `Alt+U`。SSH 客户端拦截 `Alt` 时，可先按一下 `Esc` 并松开，再按对应字母。

| 操作 | 快捷键 |
| --- | --- |
| 保存 | `Ctrl+O`，确认文件名后按回车 |
| 退出 | `Ctrl+X` |
| 撤销上一步 | `Alt+U` |
| 重做上一步 | `Alt+E` |
| 查找 | `Ctrl+W`，输入关键词后按回车 |
| 查找下一处 | `Alt+W` |
| 查找并替换 | `Ctrl+\`，按提示输入查找和替换内容 |
| 跳到指定行 | `Ctrl+_`，输入行号后按回车 |
| 剪切当前行 | `Ctrl+K` |
| 粘贴刚剪切的内容 | `Ctrl+U` |
| 查看帮助 | `Ctrl+G` |

## 3. 保存、放弃和验证

- **保存并退出：** `Ctrl+O` → 核对文件名 → 回车 → `Ctrl+X`。
- **放弃未保存的修改：** `Ctrl+X` → 提示是否保存时按 `N`。如果已经保存并退出，重新打开不能靠 `Alt+U` 恢复，需从备份恢复或手工改回。
- **验证生效：** Nano 只负责保存文件，不负责加载配置。按对应手册执行生效和验收命令。例如，确认 `99-nginx.conf` 内的参数都应应用后，执行 `sudo sysctl -p /etc/sysctl.d/99-nginx.conf`；若修改了 `net.core.somaxconn`，再用 `sysctl net.core.somaxconn` 确认输出等于设定值。
