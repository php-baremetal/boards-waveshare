---
eyebrow: 'boards-waveshare · ESP32-P4'
lede:    'ESP32-P4 module board with a microSD slot on SDMMC and no network.'
see_also:
  - { href: '../overview.md', meta: 'Overview' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-files.md', meta: 'SDK', label: 'Board files' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-overrides.md', meta: 'SDK', label: 'Board overrides' }
prev: { label: 'Waveshare ESP32-P4-ETH', href: './waveshare-esp32-p4-eth.md' }
next: { label: 'Waveshare ESP32-P4-WIFI6', href: './waveshare-esp32-p4-wifi6.md' }
---

# Waveshare ESP32-P4-Pico

Board id `waveshare-esp32-p4-pico`, file `boards/esp32/waveshare-esp32-p4-pico.json`.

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

Pins are GPIO numbers, or pins of the board's expander (`exio1`). The keys are described in
[Board files](https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-files.md); a project changes them with
[board overrides](https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-overrides.md).

## Use it in a project

<!-- @code-block language="bash" label="in the project folder" -->
```bash
composer require php-baremetal/boards-waveshare
```
<!-- @endcode-block -->

<!-- @code-block language="json" label="composer.json, extra.baremetal" -->
```json
{
  "sdk": "esp32@^2.0",
  "board": "waveshare-esp32-p4-pico",
  "runtime": "init-loop",
  "storage": "microsd"
}
```
<!-- @endcode-block -->

## Notes

- The microSD slot is SDMMC slot 0 in 4-bit mode on its default pins (clk 43, cmd 44, d0 39, d1 40, d2 41, d3 42).
- No network block: the `web-server` runtime and ext-wifi are not available on this board.
