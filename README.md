# crDroid garnet RAM Fix

Magisk / KernelSU / APatch module that fixes the silent background-app kills on crDroid 12.12 Redmi Note 13 Pro 5G (`garnet`). Social apps being killed in the background, notification-pinned services dying silently, and "the app I just left is dead when I switch back", all while ~6 GB of RAM shows as free.

## the issue

1. CachedAppOptimizer "FULL" compaction (`MADV_PAGEOUT`) pages cached apps out to
   zram while gigabytes of RAM are free (~2 GB swap used with ~7 GB available).
2. Background wakes (push notifications etc.) refault those pages → a permanent
   refault loop (`pswpin` ≈ 4200 pages/s, `workingset_refault_anon` ≈ `pswpin`,
   zero actual reclaim).
3. Android 16 `lmkd` (`lmkd_native`) scores that refault rate as "thrashing" and
   kills on thrashing / PSI-stall conditions → 605 `LOW_MEMORY` exits with free RAM.
4. `ro.lmk.medium=700` (AOSP default is 800) makes `PREVIOUS_APP_ADJ` killable at
   medium pressure → "the app I just switched away from gets killed".
5. Aggravators: `vm.page-cluster=3` (vendor intends 0; something resets it),
   `swappiness=100`, and the vendor `garnet` vs `garnet_global` product-name
   mismatch that silently disables the intended garnet tuning block.

## what the module does

Applied at boot (after the vendor post-boot scripts) and kept in place by a
watchdog, from `/data/adb/crdroid-garnet-ram-fix/`:

| Fix | Setting | Value (before → after) |
|---|---|---|
| Kill depth | `ro.lmk.medium` | 700 → 800 (AOSP default) |
| Thrashing tolerance | `lmkd_native/thrashing_limit` | 100 → 400 |
| PSI tolerance | `lmkd_native/psi_partial_stall_ms` | → 150 |
| PSI tolerance | `lmkd_native/psi_complete_stall_ms` | → 900 (≤ PSI window) |
| Stop compaction churn | `activity_manager/use_compaction` | true → false |
| Cheap zram refaults | `vm.page-cluster` | 3 → 0 |
| Less aggressive swap | `vm.swappiness` | 100 → 60 |

Also runs `device_config set_sync_disabled_for_tests persistent` so GMS config sync
cannot overwrite the values, `setprop lmkd.reinit 1` so lmkd re-reads its
configuration, and deletes the dead keys written by v1.0.x/v1.1.x
(`compact_full_oom_adj`, `compact_throttle_full_full`, `use_full_compaction`,
`use_recompression` - see "Safety notes").

The watchdog re-applies any setting that gets reset (default: every 60 s,
reads only while values are stable). This covers the unresolved "who resets
`vm.page-cluster` to 3" issue without having to identify the culprit.

## Install

1. Zip the module folder: `./build.sh`
2. Flash the zip from Magisk / KernelSU / APatch, reboot.
3. Optional: press the module's Action button any time to see the effective
   values and re-apply immediately.

## Configuration

`/data/adb/crdroid-garnet-ram-fix/config.sh` (created on install, editable any time):

| Key | Default | Meaning |
|---|---|---|
| `CFG_DISABLE_COMPACTION` | `1` | `use_compaction false` — stop CachedAppOptimizer app compaction (kills the refault loop at the source) |
| `CFG_FIX_LMKD` | `1` | `ro.lmk.medium` + `lmkd_native` tolerances |
| `CFG_FIX_VM` | `1` | `vm.page-cluster=0`, `vm.swappiness=60` |
| `CFG_WATCHDOG` | `1` | Keep re-applying settings if something resets them |
| `CFG_WATCHDOG_INTERVAL` | `60` | Watchdog period (seconds) |

v1.1.x configs are migrated automatically at install time (backup in
`config.sh.v1.1.bak`): the old `CFG_DISABLE_FULL_COMPACTION` intent maps onto
`CFG_DISABLE_COMPACTION` (see "Safety notes (v1.1.x dead keys)").

## Verify

- Action button shows before/after values and a live churn check (5 s `vmstat`
  delta: `pswpout`/`pswpin`/`workingset_refault_anon`/`pgmajfault` rates plus a
  verdict line).
- Log: `/data/adb/crdroid-garnet-ram-fix/logs/garnetfix.log` (only logs actual changes).
- Expected result after a day of use:
  - `pswpin ≈ 0` while idle; `am_compact` events stop entirely
  - no new `reason=3 (LOW_MEMORY)` entries in `dumpsys activity exit-info`
  - `use_compaction=false` under `Compaction settings` in `dumpsys activity -a`
  - `page-cluster=0`, `swappiness=60`, `ro.lmk.medium=800` in the sysctl/prop dumps

## Uninstall

`uninstall.sh` deletes the module's DeviceConfig overrides (only the keys the module
manages  the ROM's own `thrashing_limit_critical` override is left alone), re-enables
DeviceConfig sync and removes `/data/adb/crdroid-garnet-ram-fix`. Runtime `resetprop` and
sysctl changes vanish at reboot.

## Layout

```
crdroid-garnet-ram-fix/
├── README.md
├── build.sh                  # packs module/ into a flashable zip
└── module/                   # <- the Magisk module (zip root)
    ├── META-INF/com/google/android/{update-binary,updater-script}
    ├── module.prop
    ├── customize.sh          # install wizard + default config
    ├── common.sh             # shared helpers (sourced by the scripts below)
    ├── post-fs-data.sh       # early: ro.lmk.medium before lmkd reads it
    ├── service.sh            # main fixes + watchdog
    ├── action.sh             # status + manual re-apply
    └── uninstall.sh          # cleanup
```
