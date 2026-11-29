# Xiaomi MiuiCit — AOSP integration for mondrian

Standalone, ROM-agnostic integration tree for Xiaomi HyperOS `com.miui.cit` on POCO F5 Pro (`mondrian`).

The project preserves Xiaomi's original CIT APK/UI/test logic. Device-specific data remains outside the APK, matching stock behavior.

## Checkout path

```text
packages/apps/MiuiCit
```

## Base integration

- installs `MiuiCit.apk` to `/product/app/MiuiCit/MiuiCit.apk`
- installs the stock mondrian config to `/odm/etc/cit_param_config.json`
- installs a small init fragment containing only stock-verified CIT torch/speaker-calibration setup
- re-signs the APK with the target ROM platform certificate because the manifest uses `android:sharedUserId="android.uid.system"`

## Prepare the APK

```bash
packages/apps/MiuiCit/tools/import-apk.sh /path/to/MiuiCit.apk
```

Analyzed stock APK SHA-256:

```text
145e4d8d8193c0ef7171ca83df1a2d901d413c11a6366a6affa1a8dde8340390
```

## Product integration

```make
$(call inherit-product, packages/apps/MiuiCit/miuicit.mk)
```

Then run:

```bash
packages/apps/MiuiCit/tools/verify-tree.sh
```

The current mondrian/sm8450-common vendor setup already supplies `qcrilhook` and `qcrilmsgtunnel`; they are not duplicated here.

## Launch

Secret code: `*#*#6484#*#*`

Direct validation launch:

```bash
adb shell am start -a com.miui.cit.MAGIC_NUMBER -n com.miui.cit/.home.HomeActivity
```

## Factory runtime

Auxiliary factory/calibration pages depend on Xiaomi CIT Wi-Fi/Bluetooth, CIT sensor services, sensor communicate, MiSys, MTD and `spkcal`. Stock declarations are preserved under `runtime/reference/`. Main tests are brought up first; optional factory runtime is enabled only after the required blobs are imported and validated.

## SELinux

No permissive policy and no broad generic `system_app` rules. Collect real AVCs first with `tools/collect-device-validation.sh`, then add only the rules actually required by mondrian.

See `analysis/PORTING_REPORT.md` and `analysis/test_matrix.csv`.

## Baseline status

The original `MiuiCit.apk` is now present and byte-verified. The repository is ready for the first base AOSP build. Optional Xiaomi factory HAL/runtime remains intentionally disabled until device validation.


## Settings six-tap integration

The repository also contains a ROM-agnostic Settings hook. On MistOS, the first tap on **Kernel version** expands the details inline; five additional taps on the expanded row launch MiuiCit. The current animated kernel row and older TextView layouts are supported. On other Settings implementations, six taps on the kernel preference launch MiuiCit. The `*#*#6484#*#*` remains supported.

Apply it from the ROM root:

```bash
packages/apps/MiuiCit/tools/apply-settings-integration.sh
```

Or prepare both product and Settings integration in one step:

```bash
packages/apps/MiuiCit/tools/setup-rom.sh device/xiaomi/mondrian/device.mk
```

See `settings/README.md`.


## Validation

Run the complete static repository audit before building:

```bash
packages/apps/MiuiCit/tools/audit-repository.sh
```

For full Xiaomi factory-runtime bring-up, collect the missing stock runtime and SELinux context files from the unpacked HyperOS image:

```sh
packages/apps/MiuiCit/tools/collect-stock-runtime.sh
```

This repository intentionally keeps optional factory HALs disabled until their ELF dependencies and enforcing-SELinux domains are verified.



## Build-system integration

The three base modules are intentionally defined in `Android.mk`, not `Android.bp`:

```text
MiuiCit
miuicit_mondrian_config
miuicit_hardware_init
```

This is deliberate. AOSP's product-package existence check is performed by Kati. Defining these
prebuilts directly in Make makes them visible to the same build layer that validates
`PRODUCT_PACKAGES`, avoiding the whole-file Soong discovery/export failure that previously caused:

```text
includes non-existent modules in PRODUCT_PACKAGES
MiuiCit
miuicit_hardware_init
miuicit_mondrian_config
```

The APK is still re-signed with the target ROM platform certificate, installed under `/product/app`,
the device config is installed to `/odm/etc`, and the init fragment to `/vendor/etc/init`.

If upgrading an older checkout that used `Android.bp`, run `tools/setup-rom.sh` once. It refreshes
only the module-finder cache and does not remove compiled objects or images.


## Fresh ROM tree: one-step integration

For the standard mondrian AOSP tree, no arguments are required after cloning this repository to
`packages/apps/MiuiCit`:

```bash
packages/apps/MiuiCit/tools/setup-rom.sh
```

The script defaults to:

```text
device/xiaomi/mondrian/device.mk
packages/apps/Settings
```

It verifies the APK/config, adds the product include, applies the six-tap Settings integration,
and refreshes only build-discovery cache when necessary. No manual PRODUCT_SOONG_NAMESPACES or
Android.bp edits are required.


## Android 17 compatibility fixes

Real device validation found two stock-APK/framework incompatibilities on Android 17:

- `CitKeyBoardCheckActivity` uses the legacy two-argument dynamic receiver registration API and
  crashes when explicit receiver export flags are enforced.
- CIT microphone tests call Xiaomi's OEM `AudioRecord.setParameters(String): int`, which is not
  exposed by AOSP Android 17 even though native AudioRecord still supports per-input parameters.

The stock APK remains byte-for-byte unchanged. `tools/setup-rom.sh` now applies a narrow,
idempotent framework compatibility patch from `compat/android17/`. The receiver exception is
limited to `com.miui.cit` running as `SYSTEM_UID`; the AudioRecord bridge preserves per-record
native semantics rather than using global AudioSystem parameters.

Manual application:

```bash
packages/apps/MiuiCit/tools/apply-framework-compat.sh
```

See `compat/android17/README.md`.
