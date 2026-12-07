<p>
  <a href="https://resonatetoinnovate.com/"><img src="static/images/resonate-to-innovate-logo.svg" alt="Resonate to Innovate" width="190" align="left"></a>
  <a href="https://resonatetoinnovate.com/"><img src="static/images/smart-edge-logo.svg" alt="Smart Edge" width="300" align="right"></a>
</p>
<br clear="both">

<h1 align="center">Pro Fingerprint</h1>

<p align="center">
  <a href="https://mrnitinsaxena.github.io/smart-edge-pro-fingerprint/"><b>Install firmware</b></a> ·
  <a href="https://github.com/mrnitinsaxena/smart-edge-pro-fingerprint/releases">Releases</a>
</p>

ESPHome firmware for the **Smart Edge Pro Fingerprint** by [Resonate to Innovate](https://resonatetoinnovate.com/): an ESP32-based fingerprint reader (Grow R503 / R503-M22) that doubles as a doorbell: touching the sensor or pressing a wired bell button rings two bell outputs. Built for [Home Assistant](https://www.home-assistant.io/).

## Features

- **Fingerprint reader:** up to 200 fingers, stored inside the reader, so recognition works even when Home Assistant or Wi-Fi is down
- **Manage fingers from Home Assistant:** enroll, cancel and delete buttons on the device page, plus an optional Home Assistant package that gives every finger a name
- **Events for automations:** every match, failed match and enrolment step is sent to Home Assistant with the finger ID
- **Finger touch sensor:** instant "finger on the sensor" signal from the reader's touch line
- **Night locator:** the ring glows slowly when idle so you can find the sensor in the dark (colour, speed and on/off in Home Assistant)
- **Doorbell:** touching the sensor or pressing the bell button rings the bell on two outputs that always switch together (adjustable ring time) and notifies Home Assistant; the chime can be silenced while the notification stays
- **Easy setup:** Wi-Fi through the device's own hotspot (works on any phone); adopt in Home Assistant and the ESPHome dashboard
- **Automatic updates:** a *Firmware update* entity in Home Assistant installs new releases from GitHub
- **Secure by default:** no shared passwords or keys; Home Assistant sets the API encryption key when it adopts the device

## Models

Every release is built for each model. A device only ever receives updates for its own model.

| Model | Variant | Firmware file |
|---|---|---|
| Pro Fingerprint | F1.I1.O2: fingerprint reader, bell button, 2 bell outputs | `pro_fingerprint/pro-fingerprint.yaml` |

## Repository layout

```
pro_fingerprint/
├── pro-fingerprint.yaml   # one file per model - the firmware the release workflow builds
├── hardware/              # pins per board revision (hw-2026.12.07.yaml)
├── packages/              # shared code: core.yaml, fingerprint.yaml, bell-io.yaml and optional features
└── examples/              # all-options.example.yaml - every setting with its default
home_assistant/            # fingerprint_users.yaml - optional Home Assistant package (names for fingers)
static/                    # web installer page and logos
.github/workflows/         # checks every model on each push, builds them on each release
```

## Getting started

1. **Install the firmware** (skip if your device came pre-installed): open the [web installer](https://mrnitinsaxena.github.io/smart-edge-pro-fingerprint/) in Chrome or Edge, connect the device by USB and click **Install firmware**.
2. **Connect it to Wi-Fi:** on your phone, join the `pro-fingerprint-xxxxxx` Wi-Fi network. The setup page opens automatically (or go to `192.168.4.1`); pick your network and enter the password.
3. **Add it to Home Assistant.** It's discovered automatically under *Settings → Devices & services*. Click **Add**.
4. **Add fingers:** set *Finger ID*, press **Enroll fingerprint** and touch the sensor as *Reader message* asks (touch, lift, touch again). Or install the [Home Assistant package](#names-for-fingers-home-assistant) to enroll by name.

### Customize the firmware (optional)

In the ESPHome dashboard the device shows up as **Discovered**. Click **Adopt** to take over its configuration, then add any of the options below.

You can also start from scratch:

```yaml
substitutions:
  label_bell: "Doorbell"
  bell_seconds: "2"

packages:
  smart_edge: github://mrnitinsaxena/smart-edge-pro-fingerprint/pro_fingerprint/pro-fingerprint.yaml@v2026.12.07.3

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
```

## Configuration options

Set any of these under `substitutions:` in your device config. See [`all-options.example.yaml`](pro_fingerprint/examples/all-options.example.yaml) for all of them.

### Fingerprint reader

| Option | Default | Description |
|---|---|---|
| `enroll_scans` | `2` | Touches per enrolment (2–6); also changeable in Home Assistant |
| `locator_colour` | `Blue` | Idle glow colour: `Red`, `Blue`, `Purple`, `Green`, `Yellow`, `Cyan` or `White` |

### Bell

| Option | Default | Description |
|---|---|---|
| `label_bell` | `Bell` | Name of the bell switch |
| `icon_bell` | `bell-ring` | [Material Design icon](https://pictogrammers.com/library/mdi/) name, without `mdi:` |
| `label_bell_button` / `icon_bell_button` | `Bell button` / `doorbell` | Name and icon of the bell-button input |
| `bell_seconds` | `1` | Default bell ring time in seconds (0.2–10); also changeable in Home Assistant |
| `gpio_invert_out_1` / `gpio_invert_out_2` | `true` | `true` = active-low relay module (IN low = relay on, the common type); `false` = high-level trigger |

### Device and network

| Option | Default | Description |
|---|---|---|
| `custom_device_name` | `pro-fingerprint-xxxxxx` | Hostname |
| `custom_friendly_name` | `Smart Edge Pro Fingerprint` | Name shown in Home Assistant |
| `custom_area` | — | Room suggested to Home Assistant when the device is first added (e.g. `Main Door`) |
| `wifi_ssid` / `wifi_password` | — | Hard-code Wi-Fi instead of using the hotspot |
| `api_key` | provisioned by HA | Fix the API encryption key (also encrypts OTA) |
| `web_username` / `web_password` | off | Enable the built-in web page (both required) |
| `wifi_power_mode` | `NONE` | `NONE`, `LIGHT` or `HIGH` power saving |
| `logger_level` | `WARN` | `DEBUG`, `INFO`, `WARN` or `ERROR` |
| `usb_logs` | `false` | Logs over the USB cable (115200 baud) |

## How it works

### Fingerprint reader

- **Ring colours:** green = recognised, red flashes = not recognised (or enrolment failed), purple flashes = enrolment scan accepted. About 3 seconds later the ring returns to the idle glow.
- **Device page in Home Assistant:** *Enroll fingerprint*, *Cancel enroll* and *Delete fingerprint* use the ID set in *Finger ID*. *Delete all fingerprints* is under the configuration entities. *Reader message* says what's happening ("Scan 1 OK – lift and place again", "Matched ID 3 (confidence 142)").
- **Events** (use them as automation triggers):

| Event | Data |
|---|---|
| `esphome.fingerprint_matched` | `finger_id`, `confidence`, `device` |
| `esphome.fingerprint_unmatched` | `device` |
| `esphome.fingerprint_enrollment_scan` | `finger_id`, `scan_num`, `device` |
| `esphome.fingerprint_enrollment_done` | `finger_id`, `device` |
| `esphome.fingerprint_enrollment_failed` | `finger_id`, `device` |
| `esphome.doorbell_pressed` | `source` (`touch` / `button`), `device` |

- **Actions** for scripts: `esphome.<device>_enroll` (`finger_id`, `num_scans`), `_cancel_enroll`, `_delete` (`finger_id`), `_delete_all`.

### Names for fingers (Home Assistant)

The reader only stores numbers. [`home_assistant/fingerprint_users.yaml`](home_assistant/fingerprint_users.yaml) is a Home Assistant package that keeps a name for each ID:

- **Fingerprint: enroll user** script: enter a name (and optionally an ID; empty = next free). It enrolls the finger and saves the name only if enrolment succeeded.
- **Fingerprint: delete user** / **delete ALL users** scripts.
- **Fingerprint Users** sensor (the list, in its `users` attribute) and **Last Fingerprint User** sensor.
- Logbook entries for every match, unknown finger and bell press.

Setup instructions are at the top of the file.

### Bell

- **Two ways to ring:** any touch on the sensor (known finger or not), or a press of the wired **Bell button**, switches **Bell** on for *Bell duration* (default 1 s) and sends `esphome.doorbell_pressed` with `source: touch` or `source: button`. It works without Home Assistant. Touches while a finger is being enrolled don't ring.
- **Bell** drives output 1 and output 2 together, so both are always in the same state.
- **Bell chime** (configuration switch): off = the bell stays silent but Home Assistant still gets the event.
- **Ring bell** button rings it from Home Assistant.

### Status LED

The on-board LED blinks when Wi-Fi or Home Assistant isn't connected; it's off when everything is fine.

## Factory reset

- **By power cycling:** switch the device off and on **5 times**, each time within 10 seconds. It erases its Wi-Fi and API key and restarts in setup mode. Fingerprints stay in the reader (use *Delete all fingerprints* to remove them).
- **From Home Assistant:** turn on the **Factory reset** switch under the device's configuration entities.

## Hardware

Board revision **2026.12.07**, variant **F1.I1.O2** (shown as *Hardware version* and *Variant* in Home Assistant). MCU: ESP32 (esp32dev, chip revision 3.0 or newer). Reader: Grow R503 or R503-M22 (**3.3 V only**).

| Function | Pin |
|---|---|
| Reader TXD (yellow) → ESP32 RX | GPIO16 |
| Reader RXD (green, brown on some batches) ← ESP32 TX | GPIO17 |
| Reader WAKEUP (blue), finger touch and bell input | GPIO27 |
| Reader VCC (red) and 3.3VT touch power (white) | 3V3 |
| Reader GND (black) | GND |
| Bell button input (push-button to GND) | GPIO32 |
| Bell outputs 1 / 2 (switch together, active-low by default) | GPIO25 / GPIO26 |
| Status LED (on-board) | GPIO2 |

Wire colours differ between reader batches; the pin order in the 6-pin plug is fixed: 1 VCC, 2 GND, 3 TXD, 4 RXD, 5 WAKEUP, 6 3.3VT.

Each board revision has its own pin file in `pro_fingerprint/hardware/` and its own model files and update channel, so a device only ever receives firmware built for its own board.

## Good to know

- **Time zone:** taken automatically from your Home Assistant.
- **Diagnostics:** CPU temperature, Home Assistant connection, reader status, capacity and security level are diagnostic entities; uptime is hidden by default.
- **Placement:** mount the reader outside and the ESP32 and outputs inside, so removing the reader gives no access to the wiring. Keep the reader cable under about 3 m.
- **Security:** like most ESPHome devices, it accepts firmware updates from your local network. Keep it on a trusted network (or an IoT VLAN), and don't expose it to the internet.

## ⚠️ Safety notice

Bell outputs that switch mains-powered loads (e.g. a mains bell) must be installed by a qualified electrician, following local wiring rules, with relays rated for the load.

## License

MIT. See [LICENSE](LICENSE).

---

<p align="center">
  Designed and built by<br><br>
  <a href="https://resonatetoinnovate.com/">
    <picture>
      <img src="static/images/resonate-to-innovate-logo.svg" alt="Resonate to Innovate" width="240">
    </picture>
  </a>
  <br>
  <a href="https://resonatetoinnovate.com/">resonatetoinnovate.com</a>
</p>
