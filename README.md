# OnePlus-Ace6-Ultra-Droidspaces
一加 Ace 6 至尊版（OnePlus Ace 6 Ultra | PMB110）适配 Droidspaces，在上游的基础上做了一些简化和改动。

## 内核选项配置更改
+ CONFIG_MACVLAN=y
+ CONFIG_CGROUP_DEVICE=y
+ CONFIG_CGROUP_PIDS=y
+ CONFIG_CFS_BANDWIDTH=y

## 关于启用 CONFIG_CGROUP_DEVICE, CONFIG_CGROUP_PIDS, CONFIG_CFS_BANDWIDTH
对于 CONFIG_CGROUP_PIDS 多次尝试适配均告终。原因在于启用后会改动 3k 多个 CRC 符号，导致厂商内核校验不通过（gki 内核 + 厂商内核），由于厂商内核是预编译的因此与改动后的内核中结构体 CRC 不一致，厂商内核拒绝加载，并 Bootloop。要解决可以尝试自己手动拉取设备树及内核源码（不过绿厂没有完整开源清单文件，基本编译不了）。

But，我发现已经有人给 6.12 的内核写了补丁 [Kernel_6.12.patch](https://github.com/Goldzxcbug/Droidspaces_Kernel_patch/blob/dc0f76bedd790b7738e5695509297ee71ca4a2c2/GKI/6.12/Kernel_6.12.patch) 修复了 6.12 gki 内核的一些问题，以及 CONFIG_CGROUP_DEVICE 的问题

最重要的是这个补丁 [fix_cgroup_limits_kabi_6.12.23.patch](https://github.com/Goldzxcbug/Droidspaces_Kernel_patch/blob/dc0f76bedd790b7738e5695509297ee71ca4a2c2/cgroup_limits/fix_cgroup_limits_kabi_6.12.23.patch) 成功解决了 CONFIG_CGROUP_PIDS 和 CONFIG_CFS_BANDWIDTH 启用后 CRC 改变的问题，实测可以正常开机

非常感谢 [Droidspaces_Kernel_patch](https://github.com/Goldzxcbug/Droidspaces_Kernel_patch) 提供了很多补丁支持
