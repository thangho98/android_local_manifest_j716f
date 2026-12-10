# LineageOS 24 for Lenovo TB-J716F (Xiaoxin Pad Pro 2021) — local manifest

My changes on top of [wanfanggreat/j716f-los24-manifests](https://github.com/wanfanggreat/j716f-los24-manifests).

| Path | Repo / branch | What |
|---|---|---|
| kernel/lenovo/sm8250 | android_kernel_lenovo_sm8250 `j716f/los24-fixes` | black screen after long screen-off (Goodix vddio, like stock ZUI), screen-wake hang, cs35l41 speakers, EROFS, battery float voltage |
| frameworks/base | android_frameworks_base `j716f/pc-mode-win11` | PC mode, magnetic cover turns screen off, clone-profile IME/autofill/passkey sharing, charging icon |
| frameworks/av | android_frameworks_av `j716f/los24-fixes` | mediaserver thumbnail crash (FrameDecoder), Dolby Codec2 |
| device/lenovo/p11_pro_plus | android_device_lenovo_p11_pro_plus `j716f/pc-mode` | device config: Dolby, PC mode tile, MindTheGapps, camera/Widevine props, overlays, lid sleep |
| vendor/lineage | android_vendor_lineage `j716f/los24-fixes` | kernel module install fixes |
| packages/apps/Launcher3 | android_packages_apps_Launcher3 `j716f/pc-mode-win11` | PC-mode taskbar / start panel |
| packages/overlays/Lineage | android_packages_overlays_Lineage `j716f/theme-overlays` | theme overlays |
| packages/modules/IntentResolver | android_packages_modules_IntentResolver `j716f/copy-image` | "copy image" share action |
| vendor/lenovo/p11_pro_plus | android_vendor_lenovo_p11_pro_plus (private) | proprietary blobs from ZUI 15.0.485 |

## Sync

```sh
repo init -u https://github.com/wanfanggreat/j716f-los24-manifests -m manifests/los24-production-e21-20261105.xml
git clone https://github.com/thangho98/android_local_manifest_j716f .repo/local_manifests-src
mkdir -p .repo/local_manifests && cp .repo/local_manifests-src/local_manifests/j716f.xml .repo/local_manifests/
repo sync -c -j8
source build/envsetup.sh && breakfast p11_pro_plus && m bacon
```

The vendor blob repo is private; without access, extract the blobs from ZUI 15.0.485 with the device tree's `extract-files.sh`.
