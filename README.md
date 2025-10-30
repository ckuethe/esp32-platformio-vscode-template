# ESP32 Template Project

Quickly getting an ESP-IDF project started because it took me a lot longer
than it should have to do this the first time.

1. Install the PlatformIO venv
2. Activate the PlatformIO venv
3. From inside this directory, with the venv active, run vscode
4. Install the PlatformIO extension in VSCode
5. Configure the project using the PlatformIO extension, eg. importing libraries or picking boards

## installing platformio
```bash
python -m venv platformio
. platformio/bin/activate
pip install platformio

# see what boards are available
pio boards | grep esp32-s3

# prevent unknown board errors, and esptool errors
pio pkg update -g -p espressif32
pio pkg install -f -t tool-esptoolpy

# I like using this board
pio project init --board rymcu-esp32-s3-devkitc-1 --ide vscode

# run vscode in this virtualenv
code -n .

# If you get errors about import, missing headers, etc.:
rm .pio/libdeps/*/integrity.dat

```

## Hardware notes

The Teyleten Robot ESP32-S3-N8R2 ESP32-S3 Development Board Wi-Fi + BLE MCU says to use
the "ESP32-S3-DevKitC-1" board. There are also different flash/psram configs; the ESP32
can says ESP32-S3-WROOM N8R2.

The closest thing I find in the supported boards list as of 2025/10/29 is the
[rymcu-esp32-s3-devkitc-1](https://github.com/platformio/platform-espressif32/blob/master/boards/rymcu-esp32-s3-devkitc-1.json)
which is a clone of the official DevKitC, but there are a couple of differences which are
documented by the [YD-ESP32-S3](https://github.com/vcc-gnd/YD-ESP32-S3) board.
[Riot-OS](https://api.riot-os.org/group__cpu__esp32__esp32s3.html) gives a very good
reference of which pins and SPI peripherals are available for what purpose


#### Interesting connections:
| Connection | Purpose |
| ---------- | ------- |
| COM | USB-Serial bridge connected to UART0 for uploading firmware, Serial0 in Arduino, console gadget, etc. |
| USB | Multipurpose USB, JTAG, OTG, ... Used to connect over USB to the target device. |
| USB-OTG | Bridge this to feed power to USB port to allow host mode **IMPORTANT** |
| IN-OUT | Bridge this to Back-feed USB power to the 5V header pin. *Optional* |
| GPIO48 | WS2812 RGB LED |
| GPIO44 | UART0RX - regular console |
| GPIO43 | UART0TX - regular console |
| GPIO20 | USB_D+ |
| GPIO19 | USB_D- |
| GPIO13 | SPI_MISO |
| GPIO12 | SPI_CLK |
| GPIO11 | SPI_MOSI |
| GPIO10 | SPI_CS |
| GPIO9 | UART1RX |
| GPIO8 | UART1TX |
| GPIO5 | I2C_SDA |
| GPIO4 | I2C_SCL |
| GPIO37 | reserved for PSRAM/FLASH |
| GPIO36 | reserved for PSRAM/FLASH |
| GPIO35 | reserved for PSRAM/FLASH |

You may be tempted to trust the datasheet for your board, eg.
[esp32-s3-usb-otg/userguide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-usb-otg/user_guide.html)
but that might be wrong or incomplete based on bootloader or efuse configuration. Instead, use
the `gpio_dump_io_configuration(stdout, SOC_GPIO_VALID_GPIO_MASK);` ESP-IDF function to print
exactly which GPIOs are available, reserved, or in use on your particular board.

SD-SPI is somewhat sensitive to signal integrity. Solderless breadboards are not the best
for permanent installation or high performance circuits but they are easy to build on.
But before you waste too much time debugging your code, make sure you're getting electrons
and bits in the first place. No, I'm not bitter at all.
