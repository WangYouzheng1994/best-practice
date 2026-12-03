# Ubuntu Server 24.04 LTS LVM 数据盘配置

如果只需要把一块盘固定挂到 `/data`，优先使用[普通数据盘挂载教程](新增数据盘挂载教程.md)。只有需要灵活划分容量、管理多个逻辑卷或规划在线扩容时，再引入 LVM。

## GPT 和 LVM 有什么区别

| 层级 | GPT | LVM |
| --- | --- | --- |
| 管理对象 | 一块磁盘上的分区表，记录分区边界和类型 | 将物理卷（PV）的空间集中到卷组（VG），再分配为逻辑卷（LV） |
| 使用方式 | 文件系统可直接建在 GPT 分区上 | 文件系统通常建在 LV 上；PV 可以是 GPT 分区，也可以是专用整盘 |
| 扩容边界 | 扩大分区通常要求其后有连续可用空间；之后还要扩文件系统 | VG 有空闲空间时可扩 LV；没有空闲时可扩现有 PV 或新增 PV，之后仍需扩文件系统 |

两者不是二选一：不使用 LVM 时是「磁盘 → GPT 分区 → ext4 → 挂载点」；本例是「磁盘 → GPT 分区 → PV → VG → LV → ext4 → 挂载点」。GPT 分区类型标记不会创建 PV，LVM 也不替代文件系统、RAID 或备份。普通线性 LV 跨盘后，任一承载该 LV 的磁盘故障都可能使整个文件系统不可用。

## 1. 在新数据盘上创建 PV、VG 和 LV

先按[普通挂载教程的设备核对要求](新增数据盘挂载教程.md#1-确认设备并创建分区)确认设备并准备备份。这里的 `/dev/sdb` 是**另一块明确可清空的新盘**，不要在已经部署的普通数据盘上重复执行；普通分区也不能靠 `pvcreate` 原地无损转换。还要确认 `vg_data` 未被占用。

```bash
sudo apt install lvm2 parted
sudo pvs
sudo vgs
sudo lvs
```

以下示例要求可用容量大于 50 GiB。按顺序执行，确认实际分区路径后再初始化；如工具提示已有签名或命名冲突，先停下来核对，不要强制覆盖。

```bash
sudo parted --script /dev/sdb mklabel gpt
sudo parted --script /dev/sdb mkpart lvm-data 1MiB 100%
sudo parted --script /dev/sdb set 1 lvm on
sudo udevadm settle
lsblk -o PATH,TYPE,SIZE,FSTYPE,MOUNTPOINTS /dev/sdb
```

```bash
sudo pvcreate /dev/sdb1
sudo vgcreate vg_data /dev/sdb1
sudo lvcreate -L 50G -n lv_data vg_data
sudo pvs
sudo vgs
sudo lvs -o lv_path,lv_size,devices
```

按业务需求分配初始大小，卷组留一部分空闲给扩容，不默认分配 `100%FREE`。确认逻辑卷路径后，**格式化 LV，不要格式化 PV**：

```bash
sudo mkfs.ext4 -L data /dev/vg_data/lv_data
sudo blkid /dev/vg_data/lv_data
```

## 2. 永久挂载和业务授权

使用逻辑卷上 **ext4 的 UUID**，不是 PV UUID。按[普通挂载教程的永久挂载步骤](新增数据盘挂载教程.md#2-配置永久挂载并验证)备份并编辑 `fstab`、校验和挂载，按需配置服务依赖。主教程的普通盘和本例是两套方案，同一个 `/data` 只能保留一条生效的配置；已有数据时先迁移，不覆盖旧挂载点。

确认挂载设备和文件系统 UUID 无误，再配置[普通用户访问权限](新增数据盘挂载教程.md#3-用普通账号读写不需要切换到-root-登录)。卷组未激活时，先用 `sudo pvs`、`sudo vgs` 和 `sudo lvs` 确认底层盘与 LV 状态；不要因盘未挂载就对底层目录授予业务写权限。

## 3. 在卷组已有空闲空间时扩容 ext4

先验证可恢复备份，核对业务挂载确实来自目标 LV、文件系统是 ext4、VG 至少还有 20 GiB 空闲且文件系统状态正常。下例给现有 LV **增加** 20 GiB，不是扩到总容量 20 GiB：

```bash
findmnt --mountpoint /data -o SOURCE,TARGET,FSTYPE,OPTIONS
sudo vgs vg_data
sudo lvs -o lv_path,lv_size,devices vg_data
```

ext4 支持在线扩大；生产上仍应在维护窗口监控并预留处置时间。先扩大 LV，成功后再扩大文件系统：

```bash
sudo lvextend -L +20G /dev/vg_data/lv_data
sudo resize2fs /dev/vg_data/lv_data
sudo lvs -o lv_path,lv_size,devices vg_data
df -hT /data
```

如果 `lvextend` 已成功而 `resize2fs` 失败，先核对两层容量并查明文件系统错误，不要盲目重跑 `lvextend` 或用 `lvreduce` 回退。正常扩容不改变文件系统 UUID，不需要改 `fstab`。VG 空间不足时，先规划扩充底层设备或添加 PV，并重新评估故障域；本节命令不适用于缩容或其他文件系统。
