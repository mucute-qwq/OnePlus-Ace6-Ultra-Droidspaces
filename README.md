# OnePlus-Ace6-Ultra-Droidspaces
一加 Ace 6 至尊版（OnePlus Ace 6 Ultra | PMB110）适配 Droidspaces，在上游的基础上做了一些简化和改动。

## 内核选项配置更改
添加了 CONFIG_MACVLAN

## 关于启用 CONFIG_CGROUP_PIDS
对于 CONFIG_CGROUP_PIDS 多次尝试适配均告终。原因在于启用后会改动 3k 多个 CRC 符号，导致厂商内核校验不通过（gki 内核 + 厂商内核），由于厂商内核是预编译的因此与改动后的内核中结构体 CRC 不一致，厂商内核拒绝加载，并 Bootloop。要解决可以尝试自己手动拉取设备树及内核源码（不过绿厂没有完整开源清单文件，基本编译不了）
