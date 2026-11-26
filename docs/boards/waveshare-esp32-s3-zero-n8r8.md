---
eyebrow: 'boards-waveshare · ESP32-S3'
lede:    'The ESP32-S3-Zero with 8 MB flash and 8 MB octal PSRAM: Wi-Fi and one WS2812 LED.'
see_also:
  - { href: '../overview.md', meta: 'Overview' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-files.md', meta: 'SDK', label: 'Board files' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-overrides.md', meta: 'SDK', label: 'Board overrides' }
prev: { label: 'Waveshare ESP32-S3-Zero', href: './waveshare-esp32-s3-zero.md' }
next: { label: 'Waveshare ESP32-P4-ETH', href: './waveshare-esp32-p4-eth.md' }
---

# Waveshare ESP32-S3-Zero (N8R8)

Board id `waveshare-esp32-s3-zero-n8r8`, file `boards/esp32/waveshare-esp32-s3-zero-n8r8.json`.

| Property | Value |
| --- | --- |
| Chip | ESP32-S3 (`esp32s3`) |
| PSRAM | octal |
| Flash | 8 MB |
| Console | `usb-jtag` |

## Blocks

| Block | Type | Keys | Handled by | Notes |
| --- | --- | --- | --- | --- |
| `network` | `wifi` | none | the SDK + [ext-wifi](package:php-baremetal/ext-wifi) | The script connects with ext-wifi. |
| `led` | `ws2812` | pin 48, order `rgb` | [led-ws2812](package:php-baremetal/led-ws2812) | One on-board LED. |

Pins are GPIO numbers, or pins of the board's expander (`exio1`). The keys are described in
[Board files](https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-files.md); a project changes them with
[board overrides](https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-overrides.md).

## Use it in a project

<!-- @code-block language="bash" label="in the project folder" -->
```bash
composer require php-baremetal/boards-waveshare
composer require php-baremetal/ext-wifi php-baremetal/led-ws2812   # the blocks you use
```
<!-- @endcode-block -->

<!-- @code-block language="json" label="composer.json, extra.baremetal" -->
```json
{
  "sdk": "esp32@^2.0",
  "board": "waveshare-esp32-s3-zero-n8r8",
  "runtime": "init-loop",
  "storage": "embedded"
}
```
<!-- @endcode-block -->

Install only the drivers of the blocks the program uses: a block without its driver is left alone.

## Notes

- The on-board LED is a single WS2812 in RGB order on GPIO 48: `Ws2812::onboard()` uses it.
