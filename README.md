# esphome-usb-drivers

## Purpose
USB device drivers on the reworked `usb_host`: drives and optical drives as storages, keyboards / mice / gamepads /
remotes, UVC cameras, Bluetooth dongles, sound cards, serial, Ethernet and WiFi adapters, the IR Toy - each takes its
devices by class.

## How it works
`usb_host` (esphome-usb-host) enumerates the devices, also behind hubs; every driver claims the devices of its class,
any number at once (`vid` / `pid` pin one device to one entry). Drives register with the storage interface
(`/usb`, `/cdrom`), HID devices feed the `hid` component, cameras become `camera` entities, sound cards speakers /
microphones, serial adapters `uart` buses, Ethernet and WiFi adapters a network interface, Bluetooth dongles an HCI
controller. `usb_uart` handles CDC ACM itself and has a driver component for each chip family (`drivers:`).

## Quick start
Chips: ESP32-S2, ESP32-S3, ESP32-P4, ESP32-S31

Needs: [esphome-usb-host](https://github.com/p1ngb4ck/esphome-usb-host) and
[esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform); for this example also
[esphome-hid](https://github.com/p1ngb4ck/esphome-hid) and
[esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface)
```yaml
external_components:
  - source: github://p1ngb4ck/esphome-usb-drivers@main
    components: [usb_storage, usb_hid]
  - {source: github://p1ngb4ck/esphome-usb-host@main, components: [usb_host]}
  - {source: github://p1ngb4ck/esphome-hid@main, components: [hid]}
  - {source: github://p1ngb4ck/esphome-storage-interface@main, components: [storage]}
  - {source: github://p1ngb4ck/esphome-esp32-platform@main, components: [esp32]}
storage:
usb_storage: [{devices: [{mount_path: /usb}]}]
usb_hid: [{id: keyboard}]
```

A USB stick at `/usb` and a keyboard. List only the drivers you use: what each of them needs is under
[Catalog](#catalog).

## Main options
| Option | What it does | Default |
|---|---|---|
| [`usb_storage: devices`](CONFIGURATION.md#usb_storage) | drives with their own `mount_path` | `/usb`, `/usb2` ... |
| [`usb_cdrom: mount_path`](CONFIGURATION.md#usb_cdrom) | mount point of the first optical drive | `/cdrom` |
| [`usb_hid: layout`, `on_text`](CONFIGURATION.md#usb_hid) | `hid` input options (esphome-hid) | - |
| [`usb_uvc: width`, `height`](CONFIGURATION.md#usb_uvc) | requested resolution | camera's best |
| [`usb_uvc: camera`](CONFIGURATION.md#usb_uvc) | the camera entity, encoder `jpeg` or `h264` (P4) | `jpeg` |
| [`usb_bluetooth: bluedroid`](CONFIGURATION.md#usb_bluetooth) | Bluedroid host on the dongle | `false` |
| [`usb_audio: speaker`](CONFIGURATION.md#usb_audio) | wanted playback format | 48 kHz, 16 bit, 2 ch |
| [`usb_uart: devices`](CONFIGURATION.md#usb_uart) | adapter `type` and its `channels` (UART IDs) | CDC ACM |
| [`usb_uart: drivers`](CONFIGURATION.md#usb_uart) | the chip drivers built in | all |
| [`irtoy: uart_id`](CONFIGURATION.md#irtoy) | the `usb_uart` channel of the IR Toy | required |
| [`usb_ethernet: manual_ip`](CONFIGURATION.md#usb_ethernet) | static address | DHCP |
| [`usb_wifi: firmware_path`](CONFIGURATION.md#usb_wifi) | storage folder with the adapter's firmware | required |

## Catalog
- Components (folder on main, configuration):
  - `usb_storage`: USB drives and card readers as storages;
    [folder](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_storage),
    [configuration](CONFIGURATION.md#usb_storage)
  - `usb_cdrom`: USB CD / DVD drives as read-only storages;
    [folder](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_cdrom),
    [configuration](CONFIGURATION.md#usb_cdrom)
  - `usb_hid`: keyboards, mice, gamepads and remotes;
    [folder](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_hid),
    [configuration](CONFIGURATION.md#usb_hid)
  - `usb_uvc`: USB cameras;
    [folder](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_uvc),
    [configuration](CONFIGURATION.md#usb_uvc)
  - `usb_bluetooth`: Bluetooth dongles;
    [folder](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_bluetooth),
    [configuration](CONFIGURATION.md#usb_bluetooth)
  - `usb_audio`: sound cards and headsets as speaker, microphone, volume and media player;
    [folder](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_audio),
    [configuration](CONFIGURATION.md#usb_audio)
  - `usb_uart`: serial adapters as `uart` buses, CDC ACM by itself;
    [folder](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_uart),
    [configuration](CONFIGURATION.md#usb_uart)
  - Chip drivers of `usb_uart`, loaded by its option `drivers`, no options of their own:
    [`usb_uart_ch34x`][f-ch34x] (CH340, CH34X), [`usb_uart_ch934x`][f-ch934x] (CH9344, CH348),
    [`usb_uart_cp210x`][f-cp210x] (CP210X), [`usb_uart_ft23xx`][f-ft23xx] (FT232, FT2232, FT4232),
    [`usb_uart_pl2303`][f-pl2303] (PL2303)
  - `serial_proxy`: ESPHome's serial proxy for every `usb_uart` adapter, also plugged in later; it reports which of RTS,
    DTR and flow control the adapter really has; ESPHome's options; [folder](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/serial_proxy)
  - `irtoy`: the USB IR Toy as infrared receiver and transmitter;
    [folder](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/irtoy),
    [configuration](CONFIGURATION.md#irtoy)
  - `usb_ethernet`: Ethernet adapters as a network interface;
    [folder](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_ethernet),
    [configuration](CONFIGURATION.md#usb_ethernet)
  - `usb_wifi`: Realtek WiFi adapters as a network interface;
    [folder](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_wifi),
    [configuration](CONFIGURATION.md#usb_wifi)
- Branches ([`main`](https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main) = the whole topic):
  [`pr/usb-storage`][b-storage], [`pr/usb-cdrom`][b-cdrom], [`pr/usb-hid`][b-hid], [`pr/usb-uvc`][b-uvc],
  [`pr/usb-uvc-video-output`][b-uvc-vo], [`pr/usb-bluetooth`][b-bt], [`pr/usb-audio`][b-audio],
  [`pr/usb-audio-dac`][b-dac], [`pr/usb-audio-media-player`][b-mp], [`pr/usb-uart`][b-uart],
  [`pr/usb-uart-ch934x`][b-ch934x], [`pr/usb-ethernet`][b-eth], [`pr/uart-debug-add-uart-settings`][b-debug]
- Needs:
  - always: [esphome-usb-host](https://github.com/p1ngb4ck/esphome-usb-host) (`usb_host`) and
    [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (`esp32`)
  - only with `usb_storage`, `usb_cdrom` or `usb_wifi`:
    [esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface) (`storage`)
  - only with `usb_hid`: [esphome-hid](https://github.com/p1ngb4ck/esphome-hid) (`hid`)
  - only with `usb_uart`, `serial_proxy` or `irtoy`: [esphome-uart-tcp](https://github.com/p1ngb4ck/esphome-uart-tcp) (`uart`)
  - only with `usb_ethernet` or `usb_wifi`:
    [esphome-network](https://github.com/p1ngb4ck/esphome-network) (`network` and its other components you use)
  - only with `usb_audio`: [esphome-audio](https://github.com/p1ngb4ck/esphome-audio) (`audio_devices`, `audio`,
    `speaker`, `ring_buffer`) and the ESPHome core of
    [esphome-package-manager](https://github.com/p1ngb4ck/esphome-package-manager): it works in `p1ngb4ck/esphome`
    `dev`, not through `external_components` on a stock ESPHome
  - only with `usb_uvc`: [esphome-esp-video](https://github.com/p1ngb4ck/esphome-esp-video) (`camera`),
    [esphome-lvgl](https://github.com/p1ngb4ck/esphome-lvgl) (`lvgl`) and
    [esphome-mipi-display](https://github.com/p1ngb4ck/esphome-mipi-display) (`display`)
  - only with `usb_bluetooth: bluedroid`: [esphome-bluetooth](https://github.com/p1ngb4ck/esphome-bluetooth)
    (`bt_host`, `bt_hci_split`); with `c6_offload` its `bt_offload`, and `esp32_hosted` of
    [esphome-network](https://github.com/p1ngb4ck/esphome-network)
- The package system's part of these components is in
  [esphome-package-manager](https://github.com/p1ngb4ck/esphome-package-manager) (`patches/`).
- All topics together: [`p1ngb4ck/esphome`](https://github.com/p1ngb4ck/esphome) `dev`, installed as the ESPHome (see
  [Branches](#branches))

[f-ch34x]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_uart_ch34x
[f-ch934x]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_uart_ch934x
[f-cp210x]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_uart_cp210x
[f-ft23xx]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_uart_ft23xx
[f-pl2303]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/main/components/usb_uart_pl2303
[b-storage]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-storage
[b-cdrom]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-cdrom
[b-hid]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-hid
[b-uvc]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-uvc
[b-uvc-vo]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-uvc-video-output
[b-bt]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-bluetooth
[b-audio]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-audio
[b-dac]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-audio-dac
[b-mp]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-audio-media-player
[b-uart]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-uart
[b-ch934x]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-uart-ch934x
[b-eth]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/usb-ethernet
[b-debug]: https://github.com/p1ngb4ck/esphome-usb-drivers/tree/pr/uart-debug-add-uart-settings

---

# Detailed version

USB device drivers for ESPHome on the reworked `usb_host`
([esphome-usb-host](https://github.com/p1ngb4ck/esphome-usb-host)): USB drives and optical drives as storages,
keyboards / mice / gamepads / remotes, UVC cameras, Bluetooth dongles, USB sound cards, USB serial adapters, the USB IR
Toy, USB Ethernet and USB WiFi adapters. Every driver takes its devices by class - plug a device in and it works, any number at once; `vid`
/ `pid` only pin one particular device to one particular entry.

Chips: ESP32-S2, ESP32-S3, ESP32-P4, ESP32-S31 (per branch below; `usb_storage`, `usb_cdrom`, `usb_uart` also H4).

Needs: `usb_host` from [esphome-usb-host](https://github.com/p1ngb4ck/esphome-usb-host) and `esp32` from
[esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) for every driver; what single drivers need
is listed under [Catalog](#catalog).

## Examples

A USB stick and a USB keyboard on an ESP32-S3 or ESP32-P4:

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-usb-drivers@main
    components: [usb_storage, usb_hid]
  - source: github://p1ngb4ck/esphome-usb-host@main
    components: [usb_host]
  - source: github://p1ngb4ck/esphome-storage-interface@main
    components: [storage]
  - source: github://p1ngb4ck/esphome-hid@main
    components: [hid]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32]

usb_host:
  enable_hubs: true

storage:

usb_storage:
  devices:
    - mount_path: /usb

usb_hid:
  - id: keyboard
    on_text:
      - logger.log:
          format: "typed '%s'"
          args: [text.c_str()]
```

A USB sound card as a speaker, with `p1ngb4ck/esphome` `dev` installed as the ESPHome (no `external_components`):

```yaml
usb_audio:
  - id: usb_sound

speaker:
  - platform: usb_audio
    usb_audio_id: usb_sound
```

## More

**[CONFIGURATION.md](CONFIGURATION.md)**: every option of every driver with examples - `usb_storage`, `usb_cdrom`,
`usb_hid` (raw reports, buttons), `usb_uvc` (formats, LVGL output, H.264), `usb_bluetooth` (firmware, Bluedroid,
offload), `usb_audio` (speaker, microphone, media player, quirks), `usb_uart` (every adapter type, multi-channel
chips, the chip drivers), `irtoy`, `usb_ethernet`, `usb_wifi`.

The options every USB driver shares (`vid`, `pid`, `blacklist`) are in esphome-usb-host's
[CONFIGURATION.md](https://github.com/p1ngb4ck/esphome-usb-host/blob/main/CONFIGURATION.md); keyboard layouts and
the input events of `usb_hid` in [esphome-hid](https://github.com/p1ngb4ck/esphome-hid/blob/main/CONFIGURATION.md).

## Branches

One branch per driver or change; `main` contains every branch. Base: ESPHome `dev` at `d09d54a773`.
UH = `pr/usb-host-refactor` of esphome-usb-host.

| Branch | Change | Chips | Needs |
|---|---|---|---|
| `pr/usb-storage` | `usb_storage`: USB mass storage (1) | S2, S3, S31, P4, H4 | `pr/storage`, UH |
| `pr/usb-cdrom` | `usb_cdrom`: USB optical drives (2) | S2, S3, S31, P4, H4 | `pr/usb-storage` |
| `pr/usb-hid` | `usb_hid`: keyboards, mice, gamepads, remotes (3) | S2, S3, S31, P4 | UH, `pr/hid` |
| `pr/usb-uvc` | `usb_uvc`: USB video class cameras (4) | S2, S3, S31, P4 | UH, `pr/camera-encoder-h264` |
| `pr/usb-uvc-video-output` | `usb_uvc`: frames through the display's video output (5) | P4 | (6) |
| `pr/usb-bluetooth` | `usb_bluetooth`: Bluetooth dongles as HCI controller (7) | S2, S3, S31, P4 | UH, (8) |
| `pr/usb-audio` | `usb_audio` rework (9) | S2, S3, S31, P4 | UH |
| `pr/usb-audio-dac` | `usb_audio` `audio_dac` platform: volume and mute | as `usb_audio` | `pr/usb-audio` |
| `pr/usb-audio-media-player` | `usb_audio` `media_player` platform (10) | as `usb_audio` | `pr/usb-audio` |
| `pr/usb-uart` | `usb_uart` rework (11) | S2, S3, S31, P4, H4 | UH, `pr/uart-runtime-line-settings` |
| `pr/usb-uart-ch934x` | `usb_uart` CH9344 / CH348: multiplexed channels, DTR / RTS | as `usb_uart` | `pr/usb-uart` |
| `pr/usb-ethernet` | `usb_ethernet`: CDC-ECM / -NCM (12) | S2, S3, S31, P4 | UH, `pr/network-usb-ethernet` |
| `pr/uart-debug-add-uart-settings` | `uart` and `usb_uart` `debug_add_uart_settings` (13) | all | `pr/usb-uart` |

1. Bulk-only, SCSI, on the storage interface, FAT / exFAT.
2. ISO 9660 through the storage interface.
3. Any number at once, through the `hid` component.
4. MJPEG over isochronous streams, any number at once.
5. Also the camera encoder option.
6. `pr/usb-uvc`, `pr/camera-encoder-option`, `pr/display-video-output`.
7. Bluedroid on the dongle, firmware download.
8. `pr/esp32-ble-start-order`.
9. Several devices, a format per device, streams open only while used, `feedback`, volume curve and quirks, up to 8
   channels.
10. ESPHome's speaker media player on the USB sound card.
11. One client for every serial adapter, RX buffer only while connected, runtime line settings.
12. A network interface beside WiFi and Ethernet.
13. The line settings in every debug line.

Branches of other topics, contained as merges: `pr/storage`
([esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface)), `pr/usb-host-refactor`
([esphome-usb-host](https://github.com/p1ngb4ck/esphome-usb-host)), `pr/hid`
([esphome-hid](https://github.com/p1ngb4ck/esphome-hid)), `pr/camera-encoder-h264`, `pr/camera-encoder-option`,
`pr/display-video-output` ([esphome-esp-video](https://github.com/p1ngb4ck/esphome-esp-video)),
`pr/esp32-ble-start-order` ([esphome-bluetooth](https://github.com/p1ngb4ck/esphome-bluetooth)),
`pr/network-usb-ethernet` ([esphome-network](https://github.com/p1ngb4ck/esphome-network)),
`pr/uart-runtime-line-settings` ([esphome-uart-tcp](https://github.com/p1ngb4ck/esphome-uart-tcp)).

All topics together: [`p1ngb4ck/esphome`](https://github.com/p1ngb4ck/esphome) `dev` is ESPHome with every topic and the
package system. Its components need its own core, so install it as the ESPHome
(`pip install https://github.com/p1ngb4ck/esphome/archive/dev.zip`), not as a source of `external_components`, which
replaces components only.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository (new components, their code, tests and documentation): MIT,
  [LICENSE-MIT](LICENSE-MIT).
- Third-party code keeps its own licence:
  - `usb_wifi/`: the register, AGC and radio init tables and the register names follow the Linux driver rtl8xxxu (Jes
    Sorensen, Bitterblue Smith, Realtek Corporation), GPL-2.0-only; see its `NOTICE.md`.

## Thanks

Thank you, [NonaSuomy](https://github.com/NonaSuomy), for parts of `usb_hid` and many of the ideas behind the USB
HID work. Everyone this project builds on:
[ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).

## Branch structure

Every branch holds only this topic's components in `components/` (for `external_components`); the ESPHome core and every other component come from the installed ESPHome or from the topic repos named above. Each `pr/` branch holds one part of this topic and says in its `BRANCH.md` what it is based on.
`main` holds all of them. UH = `pr/usb-host-refactor` of p1ngb4ck/esphome-usb-host, EV = p1ngb4ck/esphome-esp-video.

| Branch | Based on |
|---|---|
| `pr/uart-debug-add-uart-settings` | `pr/usb-uart` |
| `pr/usb-audio` | UH |
| `pr/usb-audio-dac` | `pr/usb-audio` |
| `pr/usb-audio-media-player` | `pr/usb-audio` |
| `pr/usb-bluetooth` | `pr/esp32-ble-start-order` of p1ngb4ck/esphome-bluetooth, UH |
| `pr/usb-cdrom` | `pr/usb-storage` |
| `pr/usb-ethernet` | `pr/network-usb-ethernet` of p1ngb4ck/esphome-network, UH |
| `pr/usb-hid` | `pr/hid` of p1ngb4ck/esphome-hid, UH |
| `pr/usb-storage` | `pr/storage` of p1ngb4ck/esphome-storage-interface, UH |
| `pr/usb-uart` | `pr/uart-runtime-line-settings` of p1ngb4ck/esphome-uart-tcp, UH |
| `pr/usb-uart-ch934x` | `pr/usb-uart` |
| `pr/usb-uvc` | `pr/camera-encoder-h264` of EV, UH |
| `pr/usb-uvc-video-output` | `pr/usb-uvc`, `pr/camera-encoder-option` of EV, `pr/display-video-output` of EV |
