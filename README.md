> **Archived December 2026.** You don't need this fork. You can get the same
> behavior by overriding upstream's config in your own ESPHome YAML.

## Shorter dry contact timings (Flash2Pass and similar)

Upstream ratgdo waits 500 ms before it accepts a dry contact press. Receivers
like the Flash2Pass may send a shorter pulse, so presses can be missed. 50 ms
has worked consistently for me since June 2024.

Upstream already toggles the door when both contacts close together (#307).
This adds only the faster timing. Tested on a v2.5i board with Security+ 2.0,
ESPHome 2026.11 and upstream commit `ac54b7e`. For other boards, change
`ratgdov25i` to your `id_prefix`.

```yaml
binary_sensor:
  - id: !remove ratgdov25i_dry_contact_open
  - id: !remove ratgdov25i_dry_contact_close
  - platform: gpio
    id: ratgdov25i_dry_contact_open
    pin:
      number: ${dry_contact_open_pin}
      inverted: true
      mode:
        input: true
        pullup: true
    name: "Dry contact open"
    entity_category: diagnostic
    filters:
      - delayed_on: 50ms
      - delayed_off: 500ms
    on_press:
      - delay: 50ms
      - if:
          condition:
            binary_sensor.is_off: ratgdov25i_dry_contact_close
          then:
            - cover.open: ratgdov25i_garage_door
      - if:
          condition:
            binary_sensor.is_on: ratgdov25i_dry_contact_close
          then:
            - cover.toggle: ratgdov25i_garage_door
  - platform: gpio
    id: ratgdov25i_dry_contact_close
    pin:
      number: ${dry_contact_close_pin}
      inverted: true
      mode:
        input: true
        pullup: true
    name: "Dry contact close"
    entity_category: diagnostic
    filters:
      - delayed_on: 50ms
      - delayed_off: 500ms
    on_press:
      - delay: 50ms
      - if:
          condition:
            binary_sensor.is_off: ratgdov25i_dry_contact_open
          then:
            - cover.close: ratgdov25i_garage_door
```

The original 2024 version is on the `toggleonopenclose` branch.


# ratgdo for ESPHome

This is a port of the ratgdo software for the v2.0/v2.5 board to ESPHome.

[Visit the github.io page to purchase boards](https://paulwieland.github.io/ratgdo/#order)

## Installation

- Flash the ESPHome based firmware using the [Web Installer](https://ratgdo.github.io/esphome-ratgdo/)

It is no longer necessary to save the rolling code counter when switching between firmware.

## First use after adding to Home Assistant

The ESPHome firmware will allow you to open the door to any position after calibration. To calibrate the door, open and close it once without stopping.

<img width="560" alt="position_demo" src="https://github.com/RATGDO/esphome-ratgdo/assets/663432/22a9873e-67bb-4b2f-bb32-70047cfe666d">

## ESPHome config

- [Security+ 2.0 for v2.0 board with ESP8266 D1 Mini](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v2board_esp8266_d1_mini.yaml)
- [Security+ 2.0 for v2.0 board with ESP8266 D1 Mini lite](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v2board_esp8266_d1_mini_lite.yaml)
- [Security+ 2.0 for v2.0 board with ESP32 D1 Mini](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v2board_esp32_d1_mini.yaml)
- [Security+ 2.0 for v2.0 board with ESP32 Lolin D2 Mini](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v2board_esp32_lolin_s2_mini.yaml)
- [Security+ 2.0 for v2.5 board with ESP8266 D1 Mini](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v25board_esp8266_d1_mini.yaml)
- [Security+ 1.0 for v2.5 board with ESP8266 D1 Mini](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v25board_esp8266_d1_mini_secplusv1.yaml)
- [Security+ 2.0 for v2.5 board with ESP8266 D1 Mini lite](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v25board_esp8266_d1_mini_lite.yaml)
- [Security+ 1.0 for v2.5 board with ESP8266 D1 Mini lite](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v25board_esp8266_d1_mini_lite_secplusv1.yaml)
- [Security+ 2.0 for v2.5 board with ESP32 D1 Mini](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v25board_esp32_d1_mini.yaml)
- [Security+ 1.0 for v2.5 board with ESP32 D1 Mini](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v25board_esp32_d1_mini_secplusv1.yaml)
- [Security+ 2.0 for v2.5i/2.52i/2.53i board](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v25iboard.yaml)
- [Security+ 1.0 for v2.5i/2.52i/2.53i board](https://github.com/RATGDO/esphome-ratgdo/blob/main/static/v25iboard_secplusv1.yaml)

- [Web Installer](https://ratgdo.github.io/esphome-ratgdo/)

![Home Assistant Screen Shot](static/hass.png)
