# SPDX-License-Identifier: GPL-2.0
# SUSFS guard LKM from KernelSU-Next (kernel/susfs at tag v3.4.2), built in-tree against this
# kernel. Adapted from the upstream DDK Makefile (out-of-tree KDIR/all/clean targets dropped).

obj-$(CONFIG_KSU_SUSFS_GUARD) += susfs_guard_lkm.o

susfs_guard_lkm-objs := susfs_main.o patch_memory.o symbol_resolver.o lsm_hook.o \
              susfs_uname.o susfs_kstat.o sus_map.o sus_path.o sus_mount.o \
              spoof_cmdline.o susfs_open_redirect.o susfs_enable_log.o \
              susfs_avc_spoof.o susfs_supercall.o susfs_hide_syms.o imports_guard.o \
              ksu_umount_gate.o susfs_fp_hook.o susfs_opath.o

# 5.14+ replaced __flush_dcache_area/__flush_icache_range with
# dcache_clean_inval_poc/caches_clean_inval_pou.  Detect which to use.
KSU_HAS_OLD_DCACHE := $(shell grep -l __flush_dcache_area $(srctree)/arch/arm64/include/asm/cacheflush.h 2>/dev/null)
ifneq ($(KSU_HAS_OLD_DCACHE),)
KSU_NEW_DCACHE_FLUSH := 0
else
KSU_NEW_DCACHE_FLUSH := 1
endif
ccflags-y += -DKSU_NEW_DCACHE_FLUSH=$(KSU_NEW_DCACHE_FLUSH)

ccflags-y += -Wno-strict-prototypes -Wno-int-conversion -Wno-gcc-compat -Wno-missing-prototypes
ccflags-y += -Wno-declaration-after-statement -Wno-unused-function

# fs/mount.h (struct mount + real_mount) is a private header
ccflags-y += -I$(srctree)/fs

# 5.10 arm64 has no per-task stack canary in the module ABI sense (see upstream Makefile);
# the kernel here uses STACKPROTECTOR_PER_TASK so the module inherits it.
