# dolby-oss

Open-source replacement for the Android side of the Dolby DAX stack on raphael (taken from nabu):

- `libdaxoss.so` (vendor/lib/soundfx) replaces `libhwdap.so`, the DMS HAL service, `libdlbdsservice`,
  `libdapparamstorage` and the AHandler shim.
- The ADSP DAP module, the tuning file `/vendor/etc/dolby/dax-default.xml` and raphael's `libqtigef`
  stay as they are.
- `libdeccfg.so` (module `libdeccfg-oss`) replaces Dolby's `libdeccfg`, the decoder config library of the
  Sony C2 decoders, and with it `libdapparamstorage` and `vendor.dolby.hardware.dms@2.0`. It has the same
  ABI (the decoders subclass `DecDynamicConfig`) and no DMS client. hardware/dolby leaves its prebuilt out
  with `TARGET_DOLBY_OSS_DECCFG := true`.

Same effect UUID (`9d4921da-8225-4f29-aefa-39537a04bcaa`) and app protocol as libhwdap, so LunarisDolby
works unchanged. In `audio_effects.xml`, point the `dap` library at `libdaxoss.so`.

## Layout
- `core/DaxModel`: tuning XML → DAP parameter sets (the DMS logic).
- `core/DapEngine`: app commands, per-device caches, commits through libqtigef (the libhwdap logic).
- `effect/DapEffect.cpp`: Android effect API glue.
- `docs/qdsp-gef.md`: the recovered GEF protocol and DSP param ids.

## Tests (phone)
`deccfg_parity` prints every libdeccfg result for a fixed set of calls; run it once with Dolby's library
and once with ours and diff (commands in `test/deccfg_parity.cpp`). The profile tables in
`deccfg/DecProfiles.inc` come from Dolby's library through `tools/gen_deccfg_profiles.py`.

## Tests (host)
    make
    ./oracle_replay dax-default.xml oracle.txt 2   # DMS output vs a capture of the blob stack
    ./engine_test dax-default.xml                  # commit protocol against a fake libqtigef

Captures come from `tools/dolby/oracle.sh` in the raphael-6-12 notes repo. They contain tuning values,
so they are not committed here.

Built with the ROM, or alone with `tools-ndk-build.sh`.
