# GPS Dog Tracker with LoRa

A homemade dog tracker built from two ESP32-based units: a transmitter on the dog and a handheld receiver with a display. The transmitter reads its position from GPS and sends it directly to the receiver over LoRa, without any mobile network.

**This project is a prototype.** Do not rely on it as your only way of finding your dog. Thoroughly test the GPS, range, power supply and battery life before use. The software has not been fully tested on the hardware.

## Parts

| Part | Qty | Use |
|---|---:|---|
| Heltec Wireless Stick Lite V3 (ESP32-S3 and SX1262), ordered variant listed as 863–928 MHz | 2 | Transmitter and receiver; the code uses 869.525 MHz |
| GPS/BDS module marketed as an ATGM336H replacement, with antenna | 2 | Position on both units; verify the module's UART and pinout |
| 868 MHz SMA male antenna | 2 | LoRa; any adapter to the Heltec board must fit the board's RF connector |
| 1.8" ST7735S SPI TFT, 128 × 160, listed as 3.3 V | 2 | One is used on the receiver; one is a spare |
| 3.7 V 3000 mAh LiPo battery, listed with PH2.0 connector | 3 | Two for the units and one spare; connector compatibility with the Heltec must be confirmed |
| 40-conductor ribbon cable, 1.27 mm pitch | 2 m | Wiring material; requires suitable termination/adapter |
| Waterproof USB-C panel connector, 2 wires | 10 | External power connection in the enclosure; wiring must be verified before use |
| 2-pole rocker switch | 5 | Possible on/off switch; DC suitability must be verified |
| M3 brass heat-set inserts | 420 pcs | Mechanical mounting in the enclosures, not electrical connection |
| Screws, selected variant BT2 | 1 set | Mechanical mounting; check size and length against the enclosure |
| Wires and enclosures | As needed | Assembly |

A BNO055 compass is **not used** in this version. STEP files for the enclosures are in `cad/`.

## Wiring

Disconnect USB and the battery before connecting wires. There are two separate Heltec Wireless Stick Lite V3 boards: one for the transmitter and one for the receiver. `GPIO17`, `GPIO18` etc. below are ESP32 GPIO numbers used by the code, not physical pin numbers or the order of pins on the board's headers. Find the pad/pin labelled with the corresponding GPIO in the pinout for your exact board revision; do not identify pins by their position in a pin or header row.

### GPS on the transmitter (TX)

Connect the GPS module to the Heltec board running `tx/tx.ino`:

| GPS module pin | Connection on the transmitter's Heltec |
|---|---|
| TXD | GPIO18 (GPS data into the ESP32) |
| RXD | GPIO17 (GPS data out of the ESP32) |
| GND | GND |
| VCC | 3V3, only if the GPS module's documentation confirms that this input supports 3.3 V. If it requires a different supply or the pin is labelled VIN, clarify this before connecting. |

### GPS on the receiver (RX)

Connect the second GPS module to the Heltec board running `rx/rx.ino`:

| GPS module pin | Connection on the receiver's Heltec |
|---|---|
| TXD | GPIO18 (GPS data into the ESP32) |
| RXD | GPIO17 (GPS data out of the ESP32) |
| GND | GND |
| VCC | 3V3, only if the GPS module's documentation confirms that this input supports 3.3 V. If it requires a different supply or the pin is labelled VIN, clarify this before connecting. |

On both units the UART data directions cross over: GPS `TXD` goes to Heltec `GPIO18`, and GPS `RXD` goes to Heltec `GPIO17`. These are the GPIO numbers the sketches set up for 9600 baud. The ordered module is marketed as an ATGM336H replacement; the product text alone does not confirm the module's exact pinout, supply voltage, UART logic level or default baud rate. Check this against the module's documentation/markings before connecting, and do not assume that different GPS breakout boards share the same regulator or pin labelling. In this setup the Heltec board's 5V pin did not supply power to the GPS when the board was running on battery. Therefore verify GPS power and operation on both USB and battery before use.

### TFT display on the receiver

Connect the display only to the receiver's Heltec board. `SCL` and `SDA` are names the display may use for SPI clock and SPI data; they do not mean this connection uses I²C.

| ST7735S display pin | Connection on the receiver's Heltec |
|---|---|
| GND | GND |
| VCC / VDC | Heltec 3V3 (the ordered module is listed as 3.3 V; check the markings on the module) |
| SCL / SCK | GPIO47 (SPI clock) |
| SDA / MOSI | GPIO35 (SPI data from Heltec to display) |
| RES / RST | GPIO38 (reset) |
| DC | GPIO48 (data/command) |
| CS | GPIO36 (chip select) |
| BLK | GPIO26 (backlight control; check that the display's BLK input tolerates the GPIO signal level) |

The GPIO numbers for the display come from `rx/rx.ino` and `display_test/display_test.ino`. Check the display's pin labels, supply requirements and signal levels before connecting; display variants may have different connectors and power requirements. `display_test` can be used to check the display before uploading the full receiver sketch.

### Antennas

- Each Heltec board has a built-in LoRa radio. The code uses GPIO8–14 internally for the radio; these signals must not be connected to an external GPS or display.
- The ordered LoRa antennas are listed as 868 MHz with an SMA male connector. Connect each antenna to its Heltec board only with an adapter that fits the board's RF connector and is rated for the antenna. Do not force together connectors that do not fit; attach the antenna before powering on the radio or transmitting.
- Connect the GPS antenna to the GPS module's own antenna connector, if the module uses a separate antenna. The GPS antenna is not connected to the Heltec board's LoRa antenna connector.

### Battery

Each Heltec board has its own battery; the transmitter and receiver do not share a battery. The ordered cells are listed as single-cell 3.7 V 3000 mAh LiPo with a PH2.0 connector. This does not confirm that the connector fits the Heltec board or that the polarity is the same. Use them only if the board's battery input and battery documentation confirm compatibility. Connect the battery only to the battery input identified in the documentation and markings for your exact board revision; this repository does not specify the physical connector or pin location. Check connector and polarity before connecting. Do not connect the battery to GPIO pins or assume that an arbitrary 3V3/5V pin is a battery input.

The program reads the board's built-in battery measurement circuit: GPIO1 measures the voltage divider, and GPIO37 controls the measurement. These are internal measurement signals, not extra battery wires. Check the board's connector, polarity and charging circuit before connecting. Avoid short circuits, use suitable battery protection, and do not charge a battery without confirming that the board's charging circuit is designed for it. A switch in the battery's positive lead can affect charging; check this for your specific wiring.

### Panel-mounted USB-C connector and switch

The ordered panel connector is listed as USB-C with **two wires**. Two wires do not carry USB data, so the connector cannot be used to program the board. The product text alone does not document the wires' polarity, any USB-C configuration, or that the connector can be used as a charging input to the Heltec board.

Do not connect the panel connector directly to the battery, GPIO pins or the 5V pin until the connector and the board's input have been identified and documented. Use the Heltec's built-in USB-C connector for programming. An external 2-wire connector may only be connected to power after you have confirmed which wire is positive/negative, what voltage it delivers, and that the board's chosen input supports this. Do not use it as a battery charger without confirming that the charging path is designed for it.

The rocker switches can optionally be used as on/off switches, but the product text's current rating alone does not confirm that the switch is suitable for LiPo DC current. Check the DC rating and polarity before placing it in series with the battery's positive lead. Until this is confirmed, neither the USB-C panel connector nor the switch should be regarded as a finished wiring guide.

## Software and upload

1. Install [Arduino IDE](https://www.arduino.cc/en/software/).
2. Add `https://espressif.github.io/arduino-esp32/package_esp32_index.json` under **Preferences → Additional Boards Manager URLs**, and install **esp32 by Espressif Systems** in Boards Manager.
3. Install the libraries **RadioLib**, **TinyGPSPlus**, **Adafruit GFX Library** and **Adafruit ST7735 and ST7789 Library** in Library Manager. Install the dependencies the IDE asks for.
4. Select **Heltec Wireless Stick Lite(V3)** under ESP32 boards and select the correct port. Optionally copy the settings from your working setup.
5. Open `tx/tx.ino` and upload it to the dog's unit. Open `rx/rx.ino` and upload it to the handheld unit. `display_test/display_test.ino` is a separate display test.
6. Open Serial Monitor at **115200 baud** for GPS and LoRa status. Use the board's USB connection for programming; an external USB connector with only power wires cannot transfer the program.

## How it works

- The dog's unit sends coordinates when the GPS has a fresh position. Satellites and HDOP are sent every fifth packet, and battery status every tenth packet. Without a fresh GPS position, a status message is sent instead.
- The transmitter uses 869.525 MHz, 125 kHz bandwidth and SF10 when movement is detected; after 30 seconds without detected movement it switches to SF12. The actual transmit interval depends on packet length and airtime.
- The receiver shows distance and direction to the dog. When walking it uses GPS course; when standing still the arrow is north-up, not compass-oriented.
- The last received dog position is stored in flash. An old or stored position is not necessarily where the dog is now.
- Battery percentage is an estimate based on voltage. The charging indicator is an uncertain heuristic, not a confirmed charging status.

The LoRa settings are made for this setup. Check the rules in force in the country where you use it, including frequency, transmit time and actual radiated power with antenna and cable. Position data is sent unencrypted in this version.

## Troubleshooting

- **DOG NO GPS:** The transmitter is in contact but has no fresh GPS position. Check power and the GPS connection, and try outdoors with a clear view of the sky.
- **NO SIGNAL / LORA ERR:** Check antennas, power, and that both units run the correct sketch and the same radio settings. See Serial Monitor for error messages.
- **GPS chars=0:** Check GPS power, common GND, and that GPS TXD is connected to GPIO18.
- **Dark or wrong display:** Check the wiring and run the display test. Some display variants may require a different `initR` setting.
- **Wrong direction when standing still:** The receiver has no compass; north is up when you are standing still.
