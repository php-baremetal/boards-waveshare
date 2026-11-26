---
eyebrow: 'boards-waveshare · ESP32-P4'
lede:    'ESP32-P4 with an ESP32-C6 companion for Wi-Fi and a microSD slot on SDMMC.'
see_also:
  - { href: '../overview.md', meta: 'Overview' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-files.md', meta: 'SDK', label: 'Board files' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-overrides.md', meta: 'SDK', label: 'Board overrides' }
prev: { label: 'Waveshare ESP32-P4-Pico', href: './waveshare-esp32-p4-pico.md' }
next: { label: 'Waveshare ESP32-P4-WIFI6-Touch-LCD-5', href: './waveshare-esp32-p4-wifi6-touch-lcd-5.md' }
---

# Waveshare ESP32-P4-WIFI6

Board id `waveshare-esp32-p4-wifi6`, file `boards/esp32/waveshare-esp32-p4-wifi6.json`.

| Property | Value |
| --- | --- |
| Chip | ESP32-P4 (`esp32p4`) |
| PSRAM | hex |
| Flash | 32 MB |
| Revision | `v1` |
| Console | `uart` |

## Blocks

| Block | Type | Keys | Handled by | Notes |
| --- | --- | --- | --- | --- |
| `microsd` | `sdio` | default pins | the SDK | The `microsd` storage (`"storage": "microsd"`). |
| `network` | `wifi-c6` | none | the SDK + [ext-wifi](package:php-baremetal/ext-wifi) | The script connects with ext-wifi. |

Pins are GPIO numbers, or pins of the board's expander (`exio1`). The keys are described in
[Board files](https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-files.md); a project changes them with
[board overrides](https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-overrides.md).

## Use it in a project

<!-- @code-block language="bash" label="in the project folder" -->
```bash
composer require php-baremetal/boards-waveshare
composer require php-baremetal/ext-wifi   # the blocks you use
```
<!-- @endcode-block -->

<!-- @code-block language="json" label="composer.json, extra.baremetal" -->
```json
{
  "sdk": "esp32@^2.0",
  "board": "waveshare-esp32-p4-wifi6",
  "runtime": "init-loop",
  "storage": "microsd"
}
```
<!-- @endcode-block -->

Install only the drivers of the blocks the program uses: a block without its driver is left alone.

## Notes

- The ESP32-C6 companion is reached over SDIO; the firmware starts the link whenever ext-wifi is installed.
- The microSD slot is SDMMC slot 0 in 4-bit mode on its default pins.
