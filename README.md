Local manifest for Redmi Note 14 Pro 4G (obsidian)
===================================================

Everything needed to add the Redmi Note 14 Pro 4G to a LineageOS based Android
17 source tree.

## Building

Initialise your ROM source as usual. The camera app is stored with Git LFS, so
install `git-lfs` and pass `--git-lfs` to `repo init`.

Add this manifest and sync:

    git clone https://github.com/xiaomi-obsidian-dev/android_local_manifests -b lineage-24.0 .repo/local_manifests
    repo sync

`zenith.xml` syncs the Zenith kernel source together with the Kleaf toolchain
into `kernel/xiaomi/zenith`. The kernel and its system_dlkm modules are built
from it during the ROM build, so no ROM-side kernel support is needed.

Build:

    source build/envsetup.sh
    breakfast obsidian
    brunch obsidian

The device tree defines the `lineage_obsidian` product. ROMs that use their own
product prefix need to rename it.
