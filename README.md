# AnkerMake M5: decoding the stock firmware

Right-to-repair research on the AnkerMake M5: how the printer's Linux board,
OTA packages and Marlin firmware work, decoded from a printer the author owns.
The custom firmware built from this work lives in the `custom-firmware` repo;
this repo is the decoding side only.

Nothing here contains keys, device identifiers, Anker firmware images or eMMC
dumps. The tools read those from your own printer (see
`firmware/reference/scripts/recovery/building-your-own-backup.md`) and from
paths you set (`firmware/reference/scripts/secrets-env.md`).

## Where to start

| Topic | Start at |
|---|---|
| Overview of the printer and what was found | `firmware/reference/FINDINGS.md`, `firmware/reference/ankermake-m5-overview.md` |
| Stock Marlin V3.1.25, decoded from the binary | `marlin/re/notes.md` |
| Bugs found in the stock firmware | `firmware/docs/marlin/stock-bugs.md` |
| Anker's custom M-codes | `firmware/docs/marlin/anker-custom-mcodes.md` |
| Reading the eMMC over Ingenic USB boot | `firmware/reference/usb-boot-protocol.md`, `firmware/reference/scripts/emmc-loader/` |
| OTA package decryption (method, no keys) | `firmware/reference/scripts/firmware-ota/` |
| MQTT, PPPP and print streaming | `firmware/reference/protocols/`, `firmware/reference/mqtt-payload-format.md` |
| Captures from the live printer | `firmware/reference/captures/` |

`marlin/re/check_homing.py` cross-checks the homing decode against the
captures and, with `M5_STOCK_BIN` pointing at your own decrypted V3.1.25 image,
against the binary itself.

Some documents link to files in `custom-firmware` (the Marlin port and its
tests); those links are relative to that repo.

## Safety

The eMMC tools write to the printer's storage only in the scripts named
`*flash*`/`*write*`. Read `firmware/reference/scripts/recovery/` and keep a
full backup before using them. Never send `M3003 V<n>` (it sets the nozzle
probe threshold).

## Licence

GPL-3.0-or-later; see [`LICENSE`](LICENSE). Files that carry their own notice
(Marlin, Anker's GPL Marlin changes, Ingenic's u-boot SPL under GPL-2.0-or-later)
keep it.
