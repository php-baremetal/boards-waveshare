---
eyebrow: 'boards-waveshare · ESP32-P4'
lede:    'ESP32-P4 with on-chip Ethernet (IP101 PHY) and a microSD slot on SDMMC.'
see_also:
  - { href: '../overview.md', meta: 'Overview' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-files.md', meta: 'SDK', label: 'Board files' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-overrides.md', meta: 'SDK', label: 'Board overrides' }
prev: { label: 'Waveshare ESP32-S3-Zero (N8R8)', href: './waveshare-esp32-s3-zero-n8r8.md' }
next: { label: 'Waveshare ESP32-P4-Pico', href: './waveshare-esp32-p4-pico.md' }
---

# Waveshare ESP32-P4-ETH

Board id `waveshare-esp32-p4-eth`, file `boards/esp32/waveshare-esp32-p4-eth.json`.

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
| `microsd` | `sdio` | pwr_en 45 | the SDK | The `microsd` storage (`"storage": "microsd"`). |
| `network` | `emac` | rst 51 | the SDK | Brought up before PHP starts when the network is on. |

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
  "board": "waveshare-esp32-p4-eth",
  "runtime": "init-loop",
  "storage": "microsd"
}
```
<!-- @endcode-block -->

## Notes

- The microSD slot is SDMMC slot 0 in 4-bit mode on its default pins (clk 43, cmd 44, d0 39, d1 40, d2 41, d3 42), with the card power switch on GPIO 45 (`pwr_en`).
- The Ethernet PHY is an IP101, reset on GPIO 51.
- The ESP32-P4 has no radio: ext-wifi is refused on this board.
