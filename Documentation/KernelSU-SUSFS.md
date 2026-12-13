# KernelSU and SUSFS

The device build uses upstream KernelSU v3.3.2 from the `KernelSU` submodule.
Build with `./build.sh --model t2s --ksu y` to include KernelSU, or add
`--susfs y` to include the kernel's SUSFS support as well.

The KernelSU config fragment enables `CONFIG_KPROBES`, which upstream
KernelSU requires. SUSFS support is added to the upstream KernelSU source by
`patches/enable-susfs.patch` when requested by the build script. The build
script also applies `patches/kernelsu-linux-5.4.patch`, which adapts upstream
KernelSU to this kernel's task-work, fsnotify, page-table, and SELinux policy
APIs. SELinux policy updates are applied in place under the 5.4 policy lock;
upstream's SELinux-hide feature is disabled because its policy-copy API is not
available on this kernel.

## SUSFS client interface

This integration exposes SUSFS operations through `KSU_IOCTL_SUSFS` on a
KernelSU ioctl file descriptor. The ioctl command and
`struct ksu_susfs_cmd` are defined in `KernelSU/uapi/supercall.h`; operation
IDs and payload structures are defined in `include/linux/susfs_def.h` and
`include/linux/susfs.h`.

The client passes a `struct ksu_susfs_cmd` with a zero `flags` field, the
`CMD_SUSFS_*` operation ID, and `arg` set to the userspace address of that
operation's payload. Operations that are not enabled in the kernel config
return `-EOPNOTSUPP`. The ioctl uses KernelSU's manager-or-root permission
check.

The existing SUSFS utility uses the legacy `prctl` interface and is not
compatible with this ioctl extension; its userspace client must be migrated
separately before it can configure SUSFS at runtime.
