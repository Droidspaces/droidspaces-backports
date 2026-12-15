# Porting to your own tree

Read this when a patch rejects on your tree. Everything here comes from applying the
series to Google's common kernels and ten vendor trees, and from booting two of them.

## Start with the probe

Android kernels carry backports that mainline stable does not, and vendor kernels stop at
whatever stable point the SoC vendor froze on. The version number alone tells you little.

```
tools/probe-kernel.sh <kernel dir>
```

Each `no` is a patch you need, each `yes` a patch you skip. The pidfd lines matter most on
4.9 and 4.14: Google merged its pidfd backport into android-4.9 and android-4.14 in mid
2019, and a vendor tree frozen before that has none of it. Samsung's Android 9 exynos9820
kernel at 4.14.113 is one such tree, its Android 10 sibling at 4.14.190 is not. Every
Android 4.19 kernel has the backport, because 4.19 shipped after it landed.

## What each kernel version needs

**5.10 and newer.** Nothing. systemd 262 boots unmodified.

**5.4.** Runs systemd 258 and 259 as is. For 260 and newer it needs the
[5.4 series](../kernel-5.4-series/README.md): the statx mount id and mount root,
`AT_EMPTY_PATH` for utimensat and faccessat2, and `close_range`. The mount API, nexthops
and the freezer are present, so neither the Droidspaces fix nor the nexthop or `frozen 0`
patches are involved. Compile-tested on Google's tree and two vendor trees, not booted.

**4.19.** The [4.19 series](../kernel-4.19-series/README.md), as is. Compile-tested on
Google's tree and applied to four vendor trees, not booted.

**4.14.** The [4.14 series](../kernel-4.14-series/README.md), after the
[pidfd backport](../pidfd-backport-4.14/README.md) if the probe says `pidfd_open no`.
Booted with systemd 259 and 262.

**4.9.** The [4.9 series](../kernel-4.9-series/README.md), after the
[pidfd backport](../pidfd-backport-4.9/README.md) if the probe says `pidfd_open no`. It is
the 4.14 series ported to 4.9 context, plus a statx syscall, which 4.9 never had and
systemd 258 no longer does without, plus the 4.11 to 4.13 features systemd uses but does
not need to boot. cgroup2 `nsdelegate` (4.13) is left out because Droidspaces mounts
cgroup2 itself. Booted on the Galaxy A01 with systemd 259 and 262.

**Below 4.9.** Do not. statx, cgroup namespaces, ambient capabilities and the cgroup2 pids
controller pile up, and the pidfd backport does not exist for them.

## Cherry-pick from the right place

Take each change from the mainline tag that introduced it, not from a later LTS. The 5.1 to
5.9 commits were written against code that still looks like 4.x. By 5.15 the same functions
had absorbed clone3, `struct kernel_clone_args`, `CLONE_INTO_CGROUP`, `pidfd_getfd()`,
`access_override_creds()` and `close_fd_get_file()`, all of which you would have to strip
out again. Use `cherry-pick -x` so the provenance stays in the commit message.

```bash
git clone --filter=blob:none --no-checkout https://github.com/torvalds/linux mainline
git -C mainline fetch --depth 1 origin tag v5.4 tag v5.8 tag v5.9
# from your kernel tree
git fetch ../mainline
git cherry-pick -x 3695eae5fe 9014143bab f5dd3d0c96
```

Compile the touched objects before a full build. `sys32.o` is the arm64 compat syscall
table and is the first thing to fail if a syscall number is wrong.

```bash
make O=out ARCH=arm64 CC=clang ... kernel/exit.o kernel/fork.o kernel/signal.o kernel/pid.o \
  net/core/sock.o net/core/rtnetlink.o fs/stat.o fs/open.o fs/file.o fs/utimes.o \
  security/selinux/nlmsgtab.o arch/arm64/kernel/sys.o arch/arm64/kernel/sys32.o
```

## Where the conflicts land

The series in this repository already have their hunks shaped as described here, which is
why one patch file fits every 4.14 or 4.19 tree tried so far. If you port by hand, or to
another series, these are the places vendors differ.

- **`kernel/fork.c`, `kernel/exit.c`, `kernel/signal.c`.** The Android pidfd backport is not
  quite mainline: `pidfd_to_pid()` in signal.c also accepts a `/proc/<pid>` fd, and 4.9 and
  4.14 still check that the parent_tidptr slot is zero. Keep the backport's shape and add
  `pidfd_pid()` and `P_PIDFD` into it. 4.9 has no `kernel_waitid()`, so the `P_PIDFD` case
  goes into the `waitid` syscall body itself.
- **`net/core/sock.c`.** Vendors edit `sock_setbindtodevice()`, and Google's own 4.19
  changed its capability check between stable points. Give `SO_BINDTOIFINDEX` its own
  helper and leave that function alone.
- **`include/uapi/asm-generic/socket.h`.** Put `SO_BINDTOIFINDEX 62` between
  `SO_PEERGROUPS` and `SO_ZEROCOPY`, with nothing after `SO_ZEROCOPY` in the context.
  Samsung appends KNOX options there, Google has `SO_TXTIME` there on 4.19. On 4.9 the last
  option is `SO_COOKIE`, so anchor on `SO_CNX_ADVICE` above it instead. The per-arch copies
  need the arch-specific values from the mainline commit.
- **Syscall tables.** Add 436 and 439 to `include/uapi/asm-generic/unistd.h`,
  `arch/arm64/include/asm/unistd32.h`, `arch/arm/tools/syscall.tbl` (on 4.9 still
  `arch/arm/kernel/calls.S`) and the x86 tables, right after `pidfd_open` (434), and raise
  `__NR_syscalls` and `__NR_compat_syscalls` to 440. 437 and 438 stay unused. These one-liners are what rejects on a tree that already
  backported other syscalls, such as Samsung's Android 13 and 14 kernels. Add the rows by
  hand and leave the counts alone if they are already 440 or more. Keep the x86 rows in a
  patch of their own; vendor x86 tables differ and nobody builds them.
- **`fs/open.c`.** The credential override block inside `faccessat` differs between
  vendors: the `non_rcu` change arrived in 4.9.190, 4.14.139 and 4.19.69, Qualcomm adds sdcardfs
  lines, KernelSU hooks sit above or inside the function. Do not touch that block. Add the
  flags argument, the flag checks, and `if (flags & AT_EACCESS) goto retry;` so the override
  is skipped with `old_cred` left NULL, then make the `out:` label conditional on
  `old_cred`. Write the hunk that changes the function head with no leading context.
- **`fs/stat.c` and `include/uapi/linux/stat.h`.** Add only `#include "mount.h"`, anchored
  on `#include <asm/unistd.h>` and the blank line after it; KernelSU trees have an include
  right there and some trees already include `internal.h`. Append `STATX_ATTR_MOUNT_ROOT`
  before the closing `#endif`, not next to `STATX_ATTR_VERITY`, which older trees lack.
- **`include/uapi/linux/fcntl.h`.** `AT_REMOVEDIR` has a two-line comment. Put the
  `AT_EACCESS` block after it, before `AT_SYMLINK_FOLLOW`, not inside the comment. Getting
  this wrong fails every file that includes fcntl.h.
- **`fs/file.c`.** 4.9's and 4.14's `__close_fd()` still clear the close-on-exec bit
  themselves, so keep that line in `pick_file()`. 4.19's does not. Neither has
  `__close_fd_get_file()`, which mainline's hunk context carries from the io_uring work.
  5.4 has it, right after `__close_fd()`, where mainline 5.9 had `do_close_on_exec()`, so
  on 5.4 the hunk anchors on that instead.
- **Syscall tables on 5.4.** Every Android 5.4 tree already has `process_madvise` at 440
  and both counts at 441, so drop the count hunks. Put 436 and 439 before the `clone3`
  rows: after them Google jumps straight to 440, LineageOS keeps the mainline "reserved
  for" comments, Samsung has its own 436, so no context after `clone3` is shared. The
  generators sort by number and the `__SYSCALL()` lines are array designators, so the
  order in the file does not matter.
- **`security/selinux/nlmsgtab.c`.** Any change to `RTM_MAX` needs matching rows and a moved
  `BUILD_BUG_ON`, or the build fails at link time under LTO with an undefined
  `__compiletime_assert_NNN`.
- **statx on 4.9.** Do not port the mainline statx commit. It changes every filesystem's
  `getattr()` and vendor filesystems would all need the same edit. Patch 4 of the
  [4.9 series](../kernel-4.9-series/README.md) implements the syscall on top of
  `vfs_getattr()` instead, in one file.
- **TIOCGPTPEER on 4.9.** Squash the three mainline commits into their v4.13 end state. The
  first one's `struct path` caching leaks and the third reverts it. 4.9's `tty_ioctl()`
  switch has no `default:` case, so the new case goes at the end of the switch.

## Trees these patches were applied to

Only the first and the Galaxy A01 were booted. The rest were apply checks on blobless
clones, and the Google trees also had their touched objects compiled.

- Samsung exynos9820, `Kernels-by-ravindu644/samsung_kernel_exynos9820_extremerom`,
  4.14.356. Booted with Fedora 44 and Arch Linux ARM.
- Google `android-4.14-stable`, 4.14.336.
- Samsung SCV41, `Kernels-by-ravindu644/samsung_kernel_SCV41_droidspaces`, 4.14.190.
- Samsung exynos9820 stock, `Kernels-by-ravindu644/samsung_kernel_exynos9820_stockrom`,
  4.14.113, after the pidfd backport.
- Google `android-4.19-stable`, 4.19.325.
- Samsung Galaxy A13, `ravindu644/android_kernel_sm_a135f`, 4.19.198.
- OnePlus sm8250, `LineageOS/android_kernel_oneplus_sm8250`, 4.19.324.
- Google Pixel 4a 5G and 5, `LineageOS/android_kernel_google_redbull`, 4.19.325.
- Samsung Galaxy S20, `LineageOS/android_kernel_samsung_universal9830`, 4.19.325, with
  four syscall table lines by hand.
- Samsung Galaxy Tab S7+ 5G, `Kernels-by-ravindu644/samsung_kernel_t976n`, 4.19.113, patch
  11 of the 4.19 series only.
- Google `android-4.9-q`, 4.9.337.
- Samsung Galaxy A01, `Kernels-by-ravindu644/samsung_kernel_a015f`, 4.9.227. Booted with
  Fedora 44 and Arch Linux ARM.
- Google `android-4.9-p-release`, 4.9.118, and `android-4.9-p`, 4.9.299, both after the
  pidfd backport.
- Google `android12-5.4`, 5.4.302.
- OnePlus Nord N200, `chararomandroid/android_kernel_oneplus_sm4350`, 5.4.300.
- Samsung Galaxy A52s 5G, `bone-machine/android_kernel_samsung_sm7325_a52s_5g`, 5.4.289,
  which already has `close_range`.

The series READMEs say per tree which patches applied, which compiled, and what, if
anything, was skipped.
