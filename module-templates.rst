Canoe module image templates
===========================

vendor_boot/vendor_ramdisk/first_stage_ramdisk/fstab.qcom is the device fstab.
It is copied without modifications from Madara273/SM8845-Stock-Modules,
commit 8519321c5e4fbe6b97ef0eade8bbb92eba1a3bf7, at the same relative path.

vendor_boot/vendor_ramdisk/lib/modules, vendor_dlkm/lib/modules and
system_dlkm/lib/modules are empty staging directories. Module inventories,
load rules and dependency metadata remain in the kernel repository under
scripts/modules. Compiled .ko files also come from the native kernel build.

The Nezuko image builder restores these three trees from this Git checkout
before packaging. It creates vendor_boot directly from the fstab, native
modules, native DTB and the Canoe image profile. It excludes the three
source trees from the ZIP, then deletes their working copies only after
images, archive signature and checksums have passed verification. Git keeps
the templates so the next build can restore them. On failure, the trees
remain available for inspection. Do not commit their post-build deletions.
