# ESP32 I2C Scanner

An ESP32 Arduino sketch that scans the I2C bus for connected 7-bit devices and prints any detected addresses in hexadecimal to the Serial Monitor. Configured for simulation in [Wokwi](https://wokwi.com/projects/483357264065400833) with an SSD1306 OLED display at address `0x3C`.

## Features

- **Full 7-bit address sweep:** Scans addresses `0x01` through `0x7E` (`1` to `126`) using Arduino's `Wire` library.
- **Explicit ESP32 I2C pins:** Initializes the I2C bus on GPIO 21 (`SDA`) and GPIO 22 (`SCL`) via `Wire.begin(21, 22)`.
- **Hexadecimal serial output:** Reports each responding device at `115200` baud as `Device found at 0x...`.
- **Single-shot boot scan:** Runs once inside `setup()` so output stays clean and readable until you reset the board or restart the simulation.
- **No external code dependencies:** Relies solely on the built-in `Wire.h` library.

## Components

The Wokwi circuit in `diagram.json` includes the OLED display under test along with extra LEDs and a pushbutton that are wired on the board but not used by this scanner sketch.

| Part ID | Component | Details | Used by `sketch.ino`? |
| --- | --- | --- | --- |
| `esp` | ESP32 DevKitC V4 | `board-esp32-devkit-c-v4` | Yes |
| `oled1` | SSD1306 OLED Display | `board-ssd1306` (`i2cAddress: 0x3c`) | Yes (I2C target) |
| `led1` | Red LED | `wokwi-led` (`color: red`) | No |
| `r1` | 220 Ω Resistor | `wokwi-resistor` (series with `led1`) | No |
| `led2` | Green LED | `wokwi-led` (`color: green`) | No |
| `r2` | 220 Ω Resistor | `wokwi-resistor` (series with `led2`) | No |
| `btn1` | Green Pushbutton | `wokwi-pushbutton` (`color: green`, `xray: 1`) | No |

## Wiring

### Active Connections (Used by the Scanner)

| From | To | Purpose |
| --- | --- | --- |
| `esp:21` (GPIO 21) | `oled1:SDA` | I2C data line (`SDA`) |
| `esp:22` (GPIO 22) | `oled1:SCL` | I2C clock line (`SCL`) |
| `esp:3V3` | `oled1:VCC` | Display power (3.3 V) |
| `esp:GND.1` | `oled1:GND` | Display ground |
| `esp:TX` / `esp:RX` | `$serialMonitor:RX` / `$serialMonitor:TX` | Serial Monitor connection in Wokwi |

### Additional Connections in `diagram.json` (Unused by `sketch.ino`)

| From | To | Purpose |
| --- | --- | --- |
| `esp:26` (GPIO 26) | `r1:2` → `r1:1` → `led1:A`, `led1:C` → `esp:GND.2` | Red LED path |
| `esp:27` (GPIO 27) | `r2:2` → `r2:1` → `led2:A`, `led2:C` → `esp:GND.3` | Green LED path |
| `esp:14` (GPIO 14) | `btn1:1.l`, `btn1:2.l` → `esp:GND.2` | Pushbutton to ground |

## How It Works

1. `setup()` opens Serial communication at `115200` baud and initializes the I2C bus with `Wire.begin(21, 22)` (`SDA` = GPIO 21, `SCL` = GPIO 22).
2. It prints `"Scanning I2C bus..."` to the Serial Monitor.
3. A `for` loop iterates `address` from `1` to `126` (`address < 127`), excluding `0x00` and `0x7F`.
4. For each address, it calls `Wire.beginTransmission(address)` followed by `Wire.endTransmission()`. If the returned status is `0` (acknowledgment received), it prints `"Device found at 0x"` followed by the address in uppercase hexadecimal.
5. After checking all addresses, it prints `"Scan complete"`.
6. `loop()` is intentionally empty, so press **EN/RST** (or restart the simulation) to run another scan.

## Expected Serial Output

With the default Wokwi circuit (SSD1306 configured at `0x3c`), the Serial Monitor at `115200` baud outputs:

```text
Scanning I2C bus...
Device found at 0x3C
Scan complete
```

## Getting Started

### Run in Wokwi

1. Open the saved project at [wokwi.com/projects/483357264065400833](https://wokwi.com/projects/483357264065400833) (or create a new ESP32 project and copy in `sketch.ino`, `diagram.json`, and `libraries.txt`).
2. Start the simulation.
3. Open the Serial Monitor (115200 baud) to view detected I2C device addresses.

### Run on Hardware (Arduino IDE)

1. Open `sketch.ino` in the Arduino IDE with ESP32 board support installed.
2. Connect your I2C device(s) to GPIO 21 (`SDA`), GPIO 22 (`SCL`), `3V3`, and `GND` (the extra LEDs and pushbutton in `diagram.json` are not required).
3. Select your ESP32 board and serial port, then upload the sketch.
4. Open the Serial Monitor at **115200 baud** and press the board's reset button if the scan completed before the monitor connected.

## Project Structure

```text
I2C_scanner/
├── sketch.ino          # ESP32 I2C bus scanner sketch
├── diagram.json        # Wokwi circuit parts and wiring
├── libraries.txt       # Wokwi library list (see Dependencies note)
└── wokwi-project.txt   # Wokwi project reference URL
```

## Customization

- **Different I2C pins:** Change the pin numbers in `Wire.begin(21, 22);` (`Wire.begin(SDA, SCL)`).
- **Testing another address in Wokwi:** Update `"i2cAddress"` on the `oled1` entry in `diagram.json` and re-run the simulation to confirm detection.
- **Repeated scanning:** Move the scan loop into `loop()` with a `delay(...)` between sweeps if you want continuous polling instead of a single boot-time scan.

## Dependencies

- **Used by `sketch.ino`:** Only the built-in `Wire.h` library.
- **Listed in `libraries.txt`:** `Adafruit SSD1306` and `Adafruit GFX Library` (see [docs.wokwi.com/guides/libraries](https://docs.wokwi.com/guides/libraries)). Neither library is `#include`d or required by this scanner sketch; they are only needed if you expand the sketch to draw on the OLED display.

## Author

- **Anonymous maker** (from `diagram.json`)