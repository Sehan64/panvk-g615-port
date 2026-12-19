# panvk-g615-port

GitHub Actions builds of a **glibc aarch64 PanVK** ICD for Mali-G615 MC6
(Dimensity 8300/8350, MT6897, `gpu_id 0xb8a31030`, CSF, kbase UAPI 1.21),
with GunaCharanTeja's deferred-wait / render-pass-merge patches ported onto
the zenithblue driver.

## What this is

- Base: [zenithblue-oss/panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android)
  at `cf70e02b` (v26.3.1 / build 122i), Mesa pin `5a07217f` (26.3.0-devel).
- Tree recipe: `prepare-rc5-tree.sh` defaults — csf-v11 ≤233 base +
  jm-v7-wip 0006..0175 (driverInfo `p0175`), i.e. exactly the deployed
  glibc library (`libvulkan_panfrost.so` sha256 `063bcf0c…`).
- Delta: `patches/*.patch`, applied with `git am` in filename order on top
  of the prepared tree. Each patch is a manual rebase of a GunaCharanTeja
  csf-v11 patch (see commit messages for the source patch number).
  Empty `patches/` = baseline p0175 reconstruction.
- Build: arm64 GitHub runner (`ubuntu-24.04-arm`), clang native build with
  the same flags as upstream `scripts/build-glibc.sh`.

Attribution: Mesa (MIT), zenithblue-oss patch stack, GunaCharanTeja
csf-v11 series. PanVK is not Vulkan-conformant.

## Download & test on device

1. Actions → latest successful run → artifact `panvk-glibc-aarch64`
   (`libvulkan_panfrost.so`, `panfrost_icd.aarch64.json`, `SHA256SUMS.txt`).
2. Copy the `.so` into the Arch chroot home as e.g. `libvulkan_panfrost_test.so`
   and make a test ICD pointing at it. **Do not overwrite the deployed lib.**
3. Test with explicit env, e.g. in chroot:
   `VK_ICD_FILENAMES=/home/Sehan/panvk_test_icd.json vulkaninfo --summary`
   then `vkcube` / games. Check `driverInfo` shows the new git sha.
4. Feature knobs (once ported): `PANVK_RP_MERGE=0`, `PANVK_LAZY_VTWAIT=0`,
   `PANVK_LAZY_CWAIT=0` disable each optimization for A/B bisection.

## Status

- [ ] Baseline p0175 CI build validated on device
- [ ] Stage 0: Guna 188 (empty-tiler NULL polygon) + 197 (OQ chain drain)
- [ ] Stage 1: Guna 205 (conditional-rendering fragment wait)
- [ ] Stage 2: Guna 199 render-pass merging (+198 stats while validating)
- [ ] Stage 3: Guna 204 lazy vertex/tiler wait
- [ ] Stage 4: Guna 208 lazy compute wait + 209 DXVK write rule
- [ ] Stage 5: Guna 210 enable-by-default (only after A/B passes)
