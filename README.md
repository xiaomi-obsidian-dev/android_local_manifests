Local manifest for Redmi Note 14 Pro 4G (obsidian)
===================================================

Everything needed to add the Redmi Note 14 Pro 4G to a Lunaris-AOSP 16.2
(Android 16) source tree.

## Building

Initialise your ROM source as usual. The camera app is stored with Git LFS, so
install `git-lfs` and pass `--git-lfs` to `repo init`.

Add this manifest and sync:

    git clone https://github.com/xiaomi-obsidian-dev/android_local_manifests -b lunaris-16.2 .repo/local_manifests
    repo sync

Build:

    source build/envsetup.sh
    lunch lineage_obsidian-bp4a-userdebug
    m bacon

Builds are vanilla by default. For a build with Google apps:

    WITH_GMS=true m bacon

The device tree defines the `lineage_obsidian` product. ROMs that use their own
product prefix need to rename it.
