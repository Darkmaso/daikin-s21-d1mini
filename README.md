# Daikin air conditioner in Home Assistant with an ESP8266 D1 mini

## Purpose

Control a Daikin ATXF series air conditioner from Home Assistant **locally**, using an ESP8266 D1 mini and a few common components connected to the indoor unit. My units are an ATXF35A5V1B and an ATXF25A5V1B on a dual-split system. The board uses the unit’s S21 service port, and ESPHome makes it available in Home Assistant as a regular climate device.

## Cost

The official Daikin module costs about €80. A Faikout module (formerly called Faikin) costs about half of that. My DIY version cost only a few euros because I already had almost all the components at home. If you have to buy everything, check whether a Faikout module is the better deal, especially if you only need one.

## Features

What you get for each indoor unit:

- **Controls:** mode, temperature, fan speed, vertical swing, Powerful and Econo
- **Temperatures:** indoor, outdoor and coil
- **Operation:** fan speed in RPM, compressor frequency, defrost
- **Energy:** power draw and kWh counters for heating and cooling, plus one kWh counter for the whole system

---

- [Purpose](#purpose)
- [Cost](#cost)
- [Features](#features)
- [Part 1: building the project](#part-1-building-the-project)
  - [Design choices](#design-choices)
  - [Materials](#materials)
  - [Wiring diagram](#wiring-diagram)
    - [What the capacitor does](#what-the-capacitor-does)
    - [Alternative: logic level converter](#alternative-logic-level-converter)
  - [Assembly and first start](#assembly-and-first-start)
  - [ESPHome code](#esphome-code)
  - [Differences between the hallway and kitchen units](#differences-between-the-hallway-and-kitchen-units)
- [Part 2: development and tests](#part-2-development-and-tests)
  - [Communication tests](#communication-tests)
    - [Test 1: loopback](#test-1-loopback)
    - [Test 2: air conditioner connected, pin 3 disconnected](#test-2-air-conditioner-connected-pin-3-disconnected)
    - [Test 3: pin 3 connected again](#test-3-pin-3-connected-again)
  - [Errors and solutions](#errors-and-solutions)
  - [Known limits](#known-limits)
  - [Files](#files)
  - [Credits](#credits)

---

# Part 1: building the project

**WARNING: there is mains voltage inside the unit.** Work only with the power disconnected at the breaker. You can damage the air conditioner and void its warranty: proceed at your own risk.

- **Use the S21 port only.** The S403 connector right next to it is not isolated and carries high voltage.
- **Never plug or unplug S21** while the air conditioner is powered.
- **Never use two power sources at once:** either the USB cable or pin 4 of the S21 port.

YouTube has videos that show how to remove the unit’s cover. Once it is open, look at the internal board and find the S21 port.

If your unit is different, check the [Faikout project](https://codeberg.org/RevK/ESP32-Faikout) to identify your model.

![Indoor unit board with the S21 port circled in red](images/s21-port.jpg)

S21 port, pins 1 to 5 from top to bottom

## Design choices

| Choice | Why |
| --- | --- |
| S21 port | Data, commands and power on a single 5-pin connector |
| Loose components, no dedicated board | Easy to find, and repairable with a soldering iron |
| D1 mini (ESP8266) | Small, cheap, with WiFi |
| BC547 transistor on the transmit line | I did not want to buy a logic level converter, and without one I had problems reading the values. I used this transistor because I already had it. **WARNING:** it inverts the signal, so the transmit pin in the code has `inverted: true`. |
| Step-down converter | Pin 1 of the S21 port has 5 V, but it is only a signal reference and must not power the ESP board. I use pin 4, which supplies 14 V, and the step-down lowers it to 5 V. Adjust it **before** connecting the ESP board. |
| Capacitor | Covers the WiFi current peaks and prevents restarts |
| Software serial | The ESP’s hardware serial lost part of the data and caused errors |

## Materials

The minimum parts are connection wires, a step-down converter, a logic level converter (see below) and an ESP8266 board. I did not buy the logic level converter: I used components I already had at home to do the same job.

Quantities are for **one** indoor unit; double everything for a dual-split system.

| Component | Quantity | Notes |
| --- | --- | --- |
| Wemos D1 mini (ESP8266) | 1 |  |
| BC547 transistor | 1 | NPN |
| 10 kΩ resistor | 5 | R2, R3, R4, R5, R6 |
| 4.7 kΩ resistor | 1 | R1; two 10 kΩ resistors in parallel also work |
| Adjustable step-down converter | 1 | Input rated for at least 20 V, output set to 5.0 V |
| 470 µF electrolytic capacitor | 1 | At least 10 V; any value from 220 to 1000 µF is fine |
| Cable with 5-pin JST EH connector (EHR-5) | 1 | 2.5 mm pitch. I used five 20 cm female-female jumper wires instead, held together with a little hot glue to form a single connector. |
| Perfboard | 1 | For the final build; mine is 30 x 70 mm |

You also need a multimeter, a soldering iron and a USB cable for the first upload.

## Wiring diagram

The circuit is the same for both indoor units. All grounds (GND) are connected together.

![Wiring diagram: S21 port, step-down, BC547 transistor, resistors and D1 mini](images/schematic.jpg)

Wiring diagram, identical for both indoor units

![D1 mini pins with the ones used in this project highlighted](images/d1-mini-pins.jpg)

ESP8266 D1 mini pinout

| From | To |
| --- | --- |
| D8 (GPIO15) | R2 10 kΩ, then BC547 base |
| BC547 base | R3 10 kΩ, then GND |
| BC547 emitter | GND |
| BC547 collector | S21 pin 3 |
| S21 pin 1 | R1 4.7 kΩ, then BC547 collector |
| S21 pin 2 | R4 10 kΩ, then D7 (GPIO13) |
| D7 | R5 and R6, 10 kΩ each, in series, then GND |
| S21 pin 4 | Step-down IN+ |
| Step-down OUT+ | D1 mini 5V |
| S21 pin 5 | Common GND: G, IN-, OUT-, emitter, R3, R6 and capacitor negative |

The capacitor goes between 5V and G, close to the D1 mini, with its positive lead on 5V.

### What the capacitor does

The capacitor is a small energy reserve next to the D1 mini. When the board transmits over WiFi, it draws very short current peaks of a few hundred mA. If the 5 V supply drops too far at that moment, the D1 mini restarts or loses its connection.

The capacitor supplies the peak and keeps the voltage stable. It also smooths the current drawn from pin 4 of the indoor unit. The ceramic capacitor already on the step-down filters fast noise, but its reserve is much smaller.

The circuit may work without it, but it is recommended. Respect the polarity: if mounted backwards, it gets damaged and can burst.

### Alternative: logic level converter

If you prefer not to use the transistor and the six resistors, you can replace them with a **bidirectional 5 V / 3.3 V MOSFET logic level converter**, such as the BSS138 type. **I have not tested this variant.**

![Wiring of the logic level converter between the S21 port and the D1 mini](images/level-converter.jpg)

Logic level converter variant, not tested

Two things change compared with the main circuit:

- **Transmission moves from D8 to D5.** D8 must be low at power-on, but the converter’s built-in resistors would pull it up and the D1 mini might not start.
- **The signal is no longer inverted.** Remove `inverted: true` from the code.

The `uart` block becomes:

```yaml
uart:
  id: s21_uart
  tx_pin: GPIO14         # D5, not inverted
  rx_pin: GPIO13         # D7
  baud_rate: 2400
  data_bits: 8
  parity: EVEN
  stop_bits: 2
```

The author of the ESPHome component mentions this solution, but notes that one user had intermittent communication with a very cheap module.

## Assembly and first start

1. **Upload the firmware over USB with ESPHome**, with the S21 port disconnected. Later updates can be done over WiFi.
2. **Adjust the step-down on its own**, without the D1 mini: power its input and turn the screw until the output reads 5.0 V. A new module may output a much higher voltage.
3. **Connect the circuit** as shown in the diagram, with the USB cable unplugged. If you use jumper wires, check that they are firmly seated and that the contacts do not touch each other.
4. **Place the board in the compartment meant for the original WiFi module, close the electrical box and restore power.** Check that the device appears in Home Assistant.
5. **Try the commands one at a time**, starting with fan only.

Expected voltages at rest, with the black probe on GND:

| Point | Voltage |
| --- | --- |
| S21 pin 1 | about 5 V |
| S21 pin 2 | about 4.6 V |
| S21 pin 3 | about 5 V |
| S21 pin 4 | about 14 V |
| D7 | about 3 V |
| D8 | about 0 V |

D8 must be low at power-on, otherwise the D1 mini does not start.

## ESPHome code

The firmware uses the [asund/esphome-daikin-s21](https://github.com/asund/esphome-daikin-s21) component and was tested with ESPHome 2026.12.3. This is the complete file for the hallway unit:

```yaml
# Daikin ATXF35A5V1B (hallway) - local control through the S21 port
# Board: Wemos D1 mini (ESP8266). TX on D8, RX on D7.

substitutions:
  name: daikin-hallway
  friendly_name: Daikin Hallway
  ap_ssid: Daikin Hallway Setup

esphome:
  name: ${name}
  friendly_name: ${friendly_name}
  min_version: "2026.12.3"   # software serial fix for the ESP8266

esp8266:
  board: d1_mini

logger:
  baud_rate: 115200      # keeps UART0 busy, so ESPHome uses the SOFTWARE serial on D8/D7

api:
  encryption:
    key: !secret daikin_api_key

ota:
  - platform: esphome
    password: !secret daikin_ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    ssid: ${ap_ssid}
    password: !secret daikin_ap_password

captive_portal:

external_components:
  - source: github://asund/esphome-daikin-s21@main
    components: [daikin_s21]

uart:
  id: s21_uart
  tx_pin:
    number: GPIO15       # D8
    inverted: true       # the BC547 inverts the signal
  rx_pin: GPIO13         # D7
  baud_rate: 2400
  data_bits: 8
  parity: EVEN
  stop_bits: 2

daikin_s21:
  uart_id: s21_uart
  debug_protocol: false

climate:
  - platform: daikin_s21
    name: Climate
    sensor: indoor_temp
    supported_modes: [heat_cool, cool, heat, dry, fan_only]
    supported_swing_modes: [vertical]

sensor:
  - platform: daikin_s21
    update_interval: 10s
    # delta: 0.0 sends a value only when it changes
    inside_temperature:
      id: indoor_temp
      name: Indoor temperature
      filters:
        - delta: 0.0
    outside_temperature:
      name: Outdoor temperature
      filters:
        - delta: 0.0
    coil_temperature:
      name: Coil temperature
      filters:
        - delta: 0.0
    fan_speed:
      name: Fan speed
      filters:
        - delta: 20      # ignores the constant 10 RPM swing
    compressor_frequency:
      name: Compressor frequency
      filters:
        - delta: 0.0
    energy:              # whole system: on one unit only, the counter is shared
      name: Energy
      filters:
        - delta: 0.0
    energy_heating:      # this indoor unit only
      name: Heating energy
      filters:
        - delta: 0.0
    energy_cooling:      # this indoor unit only
      name: Cooling energy
      filters:
        - delta: 0.0
    power:               # this indoor unit only, indicative
      name: Power
      filters:
        - delta: 0.0
  - platform: uptime
    name: Uptime         # back to zero means the board restarted
    update_interval: 60s
  - platform: wifi_signal
    name: WiFi signal
    update_interval: 60s

switch:
  - platform: daikin_s21
    powerful:
      name: Powerful
    econo:
      name: Econo

binary_sensor:
  - platform: daikin_s21
    online:
      name: Unit on
    defrost:
      name: Defrost

text_sensor:
  - platform: daikin_s21
    model:
      name: Model
    software_version:
      name: Software version
```

**Do not remove `baud_rate: 115200` from the logger.** It forces ESPHome to use the software serial on D8 and D7. At startup, the log must show `Using software serial`.

**The `delta` filters** send a value to Home Assistant only when it changes. The fan has a higher threshold because its reading keeps swinging by 10 RPM.

Passwords and keys go in the `secrets.yaml` file, which must never be published:

```yaml
wifi_ssid: "your-network"
wifi_password: "your-network-password"
# 32 random bytes in base64: openssl rand -base64 32
daikin_api_key: "YOUR_KEY_HERE"
daikin_ota_password: "choose-a-password"
# at least 8 characters
daikin_ap_password: "choose-a-password"
```

## Differences between the hallway and kitchen units

Circuit and controls are the same. In the code, only the names and the whole-system energy sensor change: that sensor is enabled **on the hallway unit only**.

|  | Hallway | Kitchen |
| --- | --- | --- |
| Indoor unit | ATXF35A5V1B | ATXF25A5V1B |
| Device name | `daikin-hallway` | `daikin-kitchen` |
| Whole-system energy | yes | no |
| Heating energy, cooling energy and power | own values | own values |
| Indoor temperature, coil and fan | own values | own values |
| Outdoor temperature | shared | shared |
| Mode, fan, swing, Powerful, Econo | yes | yes |
| “Model” sensor | stays empty | stays empty |

**How much each unit uses:** each indoor unit has its own heating and cooling counters. In a one-hour test with only the kitchen unit heating, its counter rose by 0.3 kWh, the hallway one did not move, and the whole-system counter also rose by 0.3 kWh. The power reading, added up over that hour, gave 0.29 kWh.

**Why whole-system energy is on the hallway unit only:** this counter is shared between the indoor units, so reading it from both would count the same kWh twice in the Energy dashboard.

**How to add the consumption to the Energy dashboard:** the total and the single units can be there together, as long as the units are marked as part of the total.

1. For each unit, create a **Group > Sensor group** helper. Select its two counters, heating and cooling, and set the type to **Sum**.
2. In the Energy dashboard, add the whole-system counter as an individual device.
3. Add the two sums, one per unit. In each one, choose the whole-system counter as the **Upstream device**, so the same kWh are not counted twice.

The sums record consumption from the moment you create them. At first the dashboard may warn that their statistics are missing: the warning goes away after a few minutes.

For the kitchen file, copy the hallway one and change these lines:

```yaml
substitutions:
  name: daikin-kitchen
  friendly_name: Daikin Kitchen
  ap_ssid: Daikin Kitchen Setup
```

Then delete the whole-system energy sensor:

```yaml
    energy:
      name: Energy
      filters:
        - delta: 0.0
```

![Finished board installed in the indoor unit, with step-down, ESP and S21 port labelled](images/installed-board.jpg)

Finished board in the WiFi module compartment. The wires can go through the central slot or the one at the top.

![Home Assistant showing the discovered ESPHome device](images/ha-discovered.jpg)

Board discovered by Home Assistant (Italian interface: “Aggiungi” means Add)

![Air conditioner controls in Home Assistant](images/ha-controls.jpg)

Air conditioner controls in Home Assistant (Italian interface: “Spento” means Off)

---

# Part 2: development and tests

This part describes the tests I ran, the known limits and the errors I met along the way.

## Communication tests

The test sends the F8 read request every 5 seconds and logs every byte received. It does not control the air conditioner. The correct reply is:

```text
>>> 02 46 38 7E 03
<<< 06 02 47 38 30 32 30 30 41 03
```

To repeat the test, make a copy of the ESPHome file, delete everything from `daikin_s21:` onwards and replace the `uart` block with this one:

```yaml
uart:
  id: s21_uart
  tx_pin:
    number: GPIO15
    inverted: true
  rx_pin: GPIO13
  baud_rate: 2400
  data_bits: 8
  parity: EVEN
  stop_bits: 2
  debug:
    direction: BOTH
    dummy_receiver: true
    after:
      timeout: 150ms
    sequence:
      - lambda: UARTDebug::log_hex(direction, bytes, ' ');

interval:
  - interval: 5s
    startup_delay: 20s
    then:
      - uart.write:
          id: s21_uart
          data: [0x02, 0x46, 0x38, 0x7E, 0x03]   # STX F 8 checksum ETX
```

### Test 1: loopback

1. Upload the test file described above.
2. Disconnect S21 completely and build the test 1 circuit.
3. In the log, look for `<<< 02 46 38 7E 03`: all five bytes, always the same.
4. Detach R2 from D8 and touch it to 3V3: **C must drop below 0.3 V** and **E must stay at 0 V**. If E rises, its connection to G is faulty.

If the voltages are wrong, the fault is on the breadboard: fix it before going on. In my run the voltages were correct but the echo never appeared, and communication still worked later. A missing echo alone does not prove a fault.

![Loopback circuit for test 1](images/test-1.jpg)

Test 1 circuit

### Test 2: air conditioner connected, pin 3 disconnected

Remove the test jumper and move R1 from the D1 mini’s 5V pin to **S21 pin 1**.

- **Only `>>>` lines:** reception is clean, go on.
- **`<<<` lines appear:** the wiring is picking up noise. Shorten and separate the wires, with a direct ground between pin 5 and G.

![Test 2 circuit with pin 3 disconnected](images/test-2.jpg)

Test 2 circuit

### Test 3: pin 3 connected again

| After `<<<` | Meaning | Next step |
| --- | --- | --- |
| `06 02 47 38 ...` | **the air conditioner replies correctly** | upload the final file |
| `02 46 38 7E 03` | echo of our own request | separate the pin 2 and pin 3 wires |
| changing bytes that were absent in test 2 | corrupted reply | check the pin 2 divider and that the software serial is active |
| nothing | the air conditioner does not receive the request | check the transistor, pin 3 and the common ground |

With the hardware serial, only 1 reply out of 10 was complete; the others had lost their beginning. With the software serial, 17 out of 17 were complete. I did not find the cause. The author of the component recommends an ESP32, or at least a hardware serial: if the configuration in this guide does not work for you, try that route.

## Errors and solutions

| Symptom | Cause | Solution |
| --- | --- | --- |
| Negative or random voltages | The common ground was missing | Direct wire between S21 pin 5 and G |
| No transmission, base at 0 V | Transistor base connected to D7 instead of D8 | Connect the base to D8 through R2 |
| D8 at 2 V at rest, so the ESP might not start | Direct connection: pin 3 of the indoor unit feeds its 5 V back to D8 | BC547 stage |
| `Unexpected` followed by changing bytes | Beginning of the reply lost with the hardware serial | Software serial |
| API key rejected by ESPHome | It was not a 32-byte base64 key | Generate it with `openssl rand -base64 32` |
| `Timeout` on F8 and FY00 | Air conditioner without power, missing ground, or D7 and D8 swapped | Check power and wiring |

## Known limits

- **If the air conditioner loses power while the D1 mini runs on USB**, the component disables the readings that get no reply after a few `Timeout` messages (`disabling ... as unsupported`). If some sensors stay empty, restart the D1 mini.
- **Isolated errors:** with ESPHome 2026.12.2, two `Rx ACK: Unexpected` errors appeared during bench tests. They were in separate runs, 7 minutes and 13 seconds after a restart. With 2026.12.3 there were no communication errors in almost 86 hours of logging, although the air conditioners were mostly off.
- **Energy counter:** with ESPHome 2026.12.2, after a power cut and a board restart it went from 1799.3 down to 1799.0 kWh. It has not dropped in the restarts since then.
- **Energy totals:** heating and cooling of both units added up to 1937.2 kWh, while the whole-system counter read 1800.8 kWh. I do not know why, so I trust the unit counters for new consumption, not for past totals.
- **Humidity:** the component has a humidity sensor, but on my units it always reads 50%, even while drying, when a separate hygrometer in the same room read about 60%. I left it out of the code.
- **“Model” sensor:** it stays empty on both units. You can remove it from the code.

## Files

| File | Use |
| --- | --- |
| `daikin-hallway.yaml` | final firmware, with the whole-system energy sensor |
| `daikin-kitchen.yaml` | final firmware for the second unit |
| `daikin-diagnostics.yaml` | communication test |
| `secrets.yaml.example` | template for passwords and keys |

## Credits

- [asund/esphome-daikin-s21](https://github.com/asund/esphome-daikin-s21): the ESPHome component used in this project, GPL-3.0 license
- [Faikout](https://codeberg.org/RevK/ESP32-Faikout): documentation of the S21 port and its protocol
- [makizm/esphome-s21](https://github.com/makizm/esphome-s21): MOSFET schematic, used for comparison

The circuit, code and text were developed with the help of AI assistants. Measurements and tests were done on real air conditioners. This project is not affiliated with Daikin.

![Workbench with the board, soldering iron and multimeter](images/workbench.jpg)

Circuit assembly and testing
