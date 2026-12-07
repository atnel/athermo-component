# ATB-THERMO: the dev board for ESPHome Studio2

![ATB-THERMO board](docs/images/atb-thermo-board.png)

> **Made for ESPHome Studio2.** ATB-THERMO is the development board for [ESPHome Studio2](https://ehs.atnel.pl/), the visual IDE by ATNEL for ESPHome projects. Details: [Made for ESPHome Studio2](#made-for-esphome-studio2).

**ATB-THERMO** is a battery-powered, multi-sensor ESP8266 board made by [ATNEL](https://ehs.atnel.pl/) as the development board for ESPHome Studio2. It works with ESPHome and Home Assistant. This repository contains:

- **`athermo`**, an ESPHome external component that controls the two power-management pins of the board,
- a **ready-to-flash reference project** that reads every sensor and shows the values on the OLED,
- the **hardware documentation**: schematic, board views, pin map.

Author: Mirosław Kardaś (ATNEL). Hardware design: Paweł Kardaś (ATNEL).

## Made for ESPHome Studio2

ATB-THERMO is the development board for [ESPHome Studio2](https://ehs.atnel.pl/), the visual IDE by ATNEL for building ESPHome projects.

- **Designed for this environment.** The name is printed on the board itself: "ATB THERMO ESPHome Studio" on the top side and "ESPHome Studio Devboard" on the bottom.
- **Native project included.** The reference project in this repository is an ESPHome Studio2 project. Put the folder into your workspace, open it in the project Wizard, compile and upload.
- **Works with the KreionAI agent.** The KreionAI agent can create, compile and upload ESPHome Studio2 projects for this board on its own.

**Get ESPHome Studio2:** https://ehs.atnel.pl

The `athermo` component is a standard ESPHome external component, so the board also works with plain ESPHome.

## Contents

- [Made for ESPHome Studio2](#made-for-esphome-studio2)
- [What is on the board](#what-is-on-the-board)
- [Pin map](#pin-map)
- [Jumpers](#jumpers)
- [Quick start](#quick-start)
- [The athermo component](#the-athermo-component)
- [Actions](#actions)
- [How wake-up by motion works](#how-wake-up-by-motion-works)
- [Deep sleep and wake-up by motion](#deep-sleep-and-wake-up-by-motion)
- [Reference project](#reference-project)
- [Battery voltage and calibration](#battery-voltage-and-calibration)
- [Troubleshooting](#troubleshooting)
- [Hardware documentation](#hardware-documentation)
- [License](#license)

## What is on the board

| Part | Details |
|---|---|
| Microcontroller | ESP8266 on a Wemos ESP-WROOM-02 board with an 18650 battery holder |
| Display | OLED SSD1306, 128x64, I2C address `0x3C` |
| Temperature, humidity, pressure | BME280, I2C address `0x76` (the footprint also accepts BMP180) |
| Light | BH1750, I2C address `0x23` |
| Temperature probe | DS18B20 on 1-Wire, two connectors (J3, J4), pull-up resistor on the board |
| Motion | PIR sensor SR602 |
| Sound | Piezo buzzer and a speaker connector (J2) |
| Indicator | Blue LED |
| Battery | Battery voltage measured on the analog input A0 |

The picture above is a rendering of an earlier revision. The current revision is 7; its real views are in [Hardware documentation](#hardware-documentation).

## Pin map

| Signal | GPIO | Wemos pin | Direction | Function |
|---|---|---|---|---|
| A0 | ADC | A0 | input | battery voltage, 0 to 4.2 V |
| SCL | GPIO5 | D1 | I2C | I2C clock |
| SDA | GPIO4 | D2 | I2C | I2C data |
| PERIPH_VCC | GPIO0 | D3 | output | power switch for the peripherals (through JP2 and transistor Q2) |
| LED | GPIO2 | D4 | output | blue LED, lit when the pin is LOW |
| PIR_CHECK | GPIO14 | D5 | input | motion signal from the PIR sensor |
| AUDIO | GPIO12 | D6 | output | buzzer or speaker |
| 1-Wire | GPIO13 | D7 | 1-Wire | DS18B20 |
| PIR_DIS | GPIO15 | D8 | output | routes the PIR signal either to reset or to PIR_CHECK |
| RX | GPIO3 | RX | UART | programming and debug |
| TX | GPIO1 | TX | UART | programming and debug |
| ESP_RST | RST | RST | input | reset and wake-up from deep sleep |

## Jumpers

| Jumper | Label | Function |
|---|---|---|
| JP1 | BUZ ON/OFF | connects or disconnects the buzzer |
| JP2 | PROG | position 2-3: normal operation, GPIO0 switches the peripheral power. Position 1-2: programming through the UART header J1, usable only after the CP2102 chip has been removed from the Wemos board |
| JP3 | PIR ON/OFF | connects or disconnects the PIR sensor power |
| JP4 | VCC CUT OFF | closed: the peripherals are powered all the time and GPIO0 has no effect. Open: the peripheral power is switched by GPIO0 |

For normal work with this component keep JP2 in position 2-3.

## Quick start

### In ESPHome Studio2

1. Copy the folder [`example/atb-thermo`](example/atb-thermo) into your ESPHome Studio2 workspace.
2. Open the project and set your WiFi name and password. The project reads them from `secrets.yaml` as `wifi_ssid` and `wifi_password`.
3. Connect the board with a USB cable, then compile and upload.

After the first upload the board shows all sensor values on the OLED. Later uploads can go over WiFi.

### In plain ESPHome

Add the component to your ESPHome configuration. ESPHome downloads it from GitHub during the build, nothing has to be copied by hand.

```yaml
esphome:
  name: atb-thermo

esp8266:
  board: esp_wroom_02

external_components:
  - source: github://atnel/athermo-component
    components: [athermo]

athermo:
  pir_dis_pin: GPIO15
  periph_vcc_pin: GPIO0

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:

ota:
  platform: esphome

logger:

i2c:
  sda: GPIO4
  scl: GPIO5
  frequency: 400kHz
  scan: true

one_wire:
  platform: gpio
  pin: GPIO13

sensor:
  - platform: bme280_i2c
    address: 0x76
    temperature:
      name: "BME280 Temperature"
    pressure:
      name: "BME280 Pressure"
    humidity:
      name: "BME280 Humidity"

  - platform: bh1750
    name: "BH1750 Illuminance"
    address: 0x23

  - platform: dallas_temp
    name: "DS18B20 Temperature"

binary_sensor:
  - platform: gpio
    name: "PIR Motion"
    pin: GPIO14
    device_class: motion
```

The `external_components` entry only tells ESPHome where the code is. The `athermo:` block is what actually starts the component, so both are required.

To stay on a fixed version, pin the release tag:

```yaml
external_components:
  - source: github://atnel/athermo-component@v1.1.0
    components: [athermo]
```

A complete project with the OLED screen, the buzzer and the battery input is in [Reference project](#reference-project).

## The athermo component

The board has two circuits that need to be set as soon as the ESP8266 starts. The component does it for you.

**Peripheral power (GPIO0).** The OLED, BME280, BH1750, DS18B20 and the LED are powered through the P-MOSFET transistor Q2. Without any control the transistor is off and these parts have no power. The component drives GPIO0 LOW at boot, which switches the power on.

**PIR routing (GPIO15).** The PIR output goes through an analog switch. While the ESP8266 sleeps, the switch sends the PIR signal to the reset input, so motion wakes the board up. While the ESP8266 runs, the same signal would reset it on every motion. The component drives GPIO15 HIGH at boot, which moves the PIR signal away from reset to the PIR_CHECK input (GPIO14), where it can be read as a normal motion sensor.

The component runs at the `HARDWARE` setup priority, so the power is on before the sensors and the display are initialised.

### Configuration

| Option | Required | Description |
|---|---|---|
| `pir_dis_pin` | yes | pin connected to PIR_DIS, GPIO15 on ATB-THERMO |
| `periph_vcc_pin` | yes | pin connected to the peripheral power switch, GPIO0 on ATB-THERMO |

State after boot: PIR_DIS is HIGH (PIR disconnected from reset), PERIPH_VCC is LOW (peripherals powered).

## Actions

### `athermo.periph_vcc_on`

Switches the peripheral power on.

```yaml
button:
  - platform: template
    name: "Peripherals power on"
    on_press:
      - athermo.periph_vcc_on
```

### `athermo.periph_vcc_off`

Switches the peripheral power off. Use it to save energy, most often just before deep sleep.

```yaml
button:
  - platform: template
    name: "Peripherals power off"
    on_press:
      - athermo.periph_vcc_off
```

### `athermo.power_cycle`

Switches the peripheral power off, waits, and switches it on again.

```yaml
button:
  - platform: template
    name: "Peripherals power cycle"
    on_press:
      - athermo.power_cycle:
          delay_ms: 500
```

| Option | Default | Description |
|---|---|---|
| `delay_ms` | `500` | time without power, in milliseconds |

Notes:

- The action blocks the device for the whole `delay_ms`, keep the value short.
- Parts that lose power also lose their settings. ESPHome configures the display and the sensors once, at boot. If the screen stays blank or a reading is missing after a power cycle, restart the device.
- With jumper JP4 closed the peripherals stay powered and the power actions have no effect.

## How wake-up by motion works

An ESP8266 can leave deep sleep only through a reset, and after a reset it does not know what caused it. ATB-THERMO solves this in hardware, with one analog switch (U2) on the PIR output. The same PIR signal first wakes the board and then tells the firmware why it woke up.

1. **Sleep.** GPIO15 (PIR_DIS) is not driven. Resistor R4 pulls it LOW and the switch connects the PIR output to the reset circuit.
2. **Motion.** The PIR output goes HIGH. Capacitor C1 passes only the rising edge, transistor Q1 pulls RST low for a moment and the ESP8266 starts. The PIR output can stay HIGH without holding the board in reset.
3. **Boot.** The `athermo` component drives PIR_DIS HIGH at once. The switch moves the PIR output from reset to PIR_CHECK (GPIO14).
4. **Wake-up source.** The SR602 sensor keeps its output HIGH for about 2.5 seconds after it detects motion, much longer than the boot takes. Read GPIO14 right after boot:
   - HIGH: the board was woken by motion,
   - LOW: the board was woken by something else, for example a timed wake-up or a watchdog reset.

```yaml
esphome:
  on_boot:
    then:
      - if:
          condition:
            lambda: 'return digitalRead(14);'
          then:
            - logger.log: "Woken by motion"
          else:
            - logger.log: "Woken by another source"
```

The example reads the pin directly, so the result does not depend on the order in which ESPHome starts its components.

There is no action that switches the PIR back to reset, and none is needed. When the ESP8266 enters deep sleep it releases GPIO15, R4 pulls PIR_DIS LOW again and the board is armed for the next motion. The PIR sensor has its own power through jumper JP3, so it stays active while the peripherals are switched off.

### Using the PIR sensor without wake-up

If you do not use deep sleep, treat the PIR sensor as an ordinary motion input. While the firmware runs, the PIR output is connected to GPIO14, so you can poll the pin or react to its changes:

```yaml
binary_sensor:
  - platform: gpio
    id: pir_check
    name: "PIR Motion"
    pin: GPIO14
    device_class: motion
    on_press:
      - logger.log: "Motion detected"
    on_release:
      - logger.log: "Motion ended"
```

The reference project in `example/atb-thermo` works this way: it shows the PIR state on the OLED and refreshes the screen on every change.

## Deep sleep and wake-up by motion

In deep sleep the ESP8266 releases its pins. GPIO15 goes LOW through a resistor on the board, the PIR signal is routed to reset again, and the first motion wakes the board up. After the wake-up the component restores the power and the PIR routing during boot.

Switch the peripherals off before going to sleep:

```yaml
esphome:
  name: atb-thermo
  on_shutdown:
    - athermo.periph_vcc_off

deep_sleep:
  run_duration: 30s
```

With the peripherals off the board draws about 120 µA in deep sleep, with the PIR sensor still active.

## Reference project

The folder [`example/atb-thermo`](example/atb-thermo) holds the firmware that ATNEL loads onto the boards in production. It shows that every part of the board works:

- BME280, BH1750, DS18B20 and the battery input are read once per second,
- one OLED screen shows all values and the PIR state,
- the buzzer gives a short tick every 3 seconds,
- every sensor is available in Home Assistant, with OTA updates and a fallback access point.

How to use it:

1. Copy the folder `example/atb-thermo` to your computer.
2. Copy `secrets.yaml.example` to `secrets.yaml` and enter your WiFi name and password.
3. Build and flash:
   - **ESPHome:** `esphome run atb-thermo.yaml`
   - **ESPHome Studio2:** put the folder into your workspace, open the project, compile and upload.

The first upload goes through USB. Later uploads can go over WiFi.

## Battery voltage and calibration

The analog input A0 measures the battery voltage. The Wemos board has its own voltage divider on this input, and ATB-THERMO adds a series resistor to the upper part of that divider.

The resistor is chosen so that with a fully charged battery (4.2 V) the ADC reading always stays below its maximum value of 1023, even with the least favourable tolerance of the resistors and of the converter itself. The whole working range of the battery can be measured and the reading never saturates.

The reference project shows the raw converter value as "ADC Raw", a number from 0 to 1023. To get the voltage in volts, calibrate your own board once, because every board has slightly different component tolerances.

Calibration step by step:

1. Measure the battery voltage with a multimeter.
2. At the same moment read the "ADC Raw" value from the OLED, from the log or from Home Assistant.
3. Divide the measured voltage by the reading. The result is the calibration factor: the number of volts per one unit of the reading.
4. The battery voltage is the reading multiplied by that factor.

Example: the multimeter shows 4.05 V and "ADC Raw" is 912. The factor is 4.05 divided by 912, about 0.00444. A reading of 850 then means 850 times 0.00444, about 3.77 V.

The relation is linear, so one measurement point is enough. For a better result take several measurements at different charge levels and use the average of the calculated factors.

In ESPHome add a multiply filter with your factor to the ADC sensor and set the unit to volts:

```yaml
sensor:
  - platform: adc
    name: "Battery Voltage"
    pin: A0
    raw: true
    unit_of_measurement: "V"
    accuracy_decimals: 2
    filters:
      - multiply: 0.00444
```

You do not have to do the calculation yourself. Give an AI agent the measured voltage and the matching "ADC Raw" reading, and it will work out the factor and add the conversion to your project.

## Troubleshooting

**The I2C scan finds no devices, the OLED is dark.**
The peripherals have no power. Check that the `athermo:` block is in your configuration and that JP2 is in position 2-3.

**The board restarts whenever something moves in front of the PIR sensor.**
The PIR signal is still routed to reset. This happens when the `athermo:` block is missing.

**The power actions seem to do nothing.**
Jumper JP4 is closed, so the peripherals are powered all the time.

**ESPHome prints `register_action(...) is missing the synchronous= parameter`.**
You are using an old copy of the component. Use version v1.1.0 or newer, and add `refresh: 0s` to the `external_components` entry once to force a new download.

**High current in deep sleep.**
Call `athermo.periph_vcc_off` in `on_shutdown`, as shown above, and keep JP4 open.

## Hardware documentation

| File | Content |
|---|---|
| [Programmer guide (PDF, Polish)](docs/ATB-THERMO_rev7_programmer_guide_PL.pdf) | pin map, jumpers, schematic, board overlays, bill of materials |
| [3D model (PDF)](docs/ATB-THERMO_rev7_3D.pdf) | interactive 3D view of revision 7, open it in Adobe Acrobat Reader |

Quick views of revision 7, for those who cannot open the 3D PDF:

| Top | Bottom |
|---|---|
| ![Top view](docs/images/atb-thermo-rev7-top.jpg) | ![Bottom view](docs/images/atb-thermo-rev7-bottom.jpg) |

Schematic:

![Schematic](docs/images/atb-thermo-rev7-schematic.png)

Board overlays:

| Top overlay | Bottom overlay |
|---|---|
| ![Top overlay](docs/images/atb-thermo-rev7-silkscreen-top.png) | ![Bottom overlay](docs/images/atb-thermo-rev7-silkscreen-bottom.png) |

## License

Released under the [MIT License](LICENSE). You may use, modify and distribute this code for any purpose, including commercial use.

Created by Mirosław Kardaś (ATNEL).

- ESPHome Studio: https://ehs.atnel.pl
- ATNEL Academy: https://akademia.atnel.pl
