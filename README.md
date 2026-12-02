# Raspberry Pi Linux Kernel Drivers

Two loadable kernel modules for the **Raspberry Pi 4B** (kernel `6.12.34+rpt-rpi-v8`), each built out-of-tree against the running kernel's headers.

| Driver | Bus / interface | Kernel subsystem | User-space interface |
|---|---|---|---|
| [`joystick`](joystick) | **I2C** (bus 1) | **Input subsystem** (polled input device) | `/dev/input/eventX`: standard ABS_X / ABS_Y events |
| [`dht11`](dht11) | **GPIO bit-banging** (single-wire protocol) | **Character device** (`cdev`, `class`, `device`) | `/dev/dht11`: `read()` plus two `ioctl` commands |

---

## joystick: I2C joystick as a Linux input device

Reads a two-axis analog joystick through an **STM32 that acts as an I2C peripheral** (firmware: [`STM32_Project/joystick`](https://github.com/wangyichengsh/STM32_Project/tree/main/joystick)), and exposes it to Linux as a standard input device. Any program that understands Linux input events (`evtest`, SDL, games) can use it without knowing about I2C.

```
Joystick ──analog──► STM32F103 (ADC + DMA) ──I2C @ 0x50──► Raspberry Pi 4B ──► /dev/input/eventX
```

**How it works**

- Gets I2C adapter 1 (`i2c_get_adapter(1)`, pins GPIO2/3) and allocates an `input_dev`.
- Declares two absolute axes, **ABS_X and ABS_Y, range 0–4095** (the STM32's 12-bit ADC), with fuzz and flat of 100 to filter noise around the centre.
- Uses the kernel's **polled input** helper (`input_setup_polling`) with a **100 ms** interval. Each poll does one 4-byte `i2c_transfer` read from address `0x50`, rebuilds the two little-endian 16-bit values, and reports them with `input_report_abs` + `input_sync`.
- If a later init step fails, the driver releases what it already acquired (input device, adapter, memory).

**Build and test**

```bash
cd joystick
make
sudo insmod joystick.ko
sudo evtest              # pick the new device; move the stick to see ABS_X / ABS_Y events
sudo rmmod joystick
```

## dht11: DHT11 temperature and humidity sensor

A character-device driver that implements the DHT11's **single-wire timing protocol** in the kernel by bit-banging a GPIO.

**Protocol implementation**

- **Start signal:** drive the line low for 20 ms, release it high, then switch the GPIO to input.
- **Handshake:** wait out the sensor's low/high response.
- **Data:** read 40 bits (humidity, humidity decimal, temperature, temperature decimal, checksum). Each bit starts with a low period; the driver waits for the rising edge, samples the line **40 µs later**, and classifies it as `1` if still high (long pulse) or `0` if low (short pulse).
- **Checksum:** verifies that the sum of the four data bytes equals the fifth byte; can be turned off for debugging.
- Handles the sign bit for negative temperatures.

**User-space interface**

| Call | Purpose |
|---|---|
| `read(fd, &data, 8)` | Triggers a measurement and returns `struct { int temp; int humi; }` |
| `ioctl(fd, SET_GPIO, n)` | Switches the data pin to kernel GPIO number `n` at run time |
| `ioctl(fd, SET_CHECKSUM, 0/1)` | Disables or enables checksum verification |

The device node `/dev/dht11` is created automatically through `class_create` / `device_create`. The default data pin is kernel GPIO **538**, which is **BCM GPIO 26** on this kernel (the GPIO chip's base is 512).

**Build and test**

```bash
cd dht11
make
sudo insmod dht11.ko

cd test
gcc test_read.c -o test_read && sudo ./test_read     # prints temp and humi
gcc set_gpio.c  -o set_gpio  && sudo ./set_gpio 539  # move the data line to BCM GPIO 27
gcc set_chk.c   -o set_chk   && sudo ./set_chk 0     # turn checksum verification off
```

---

## Known limitations / next steps

- **Device tree:** both drivers hard-code their bus or pin. Moving to a device-tree overlay with a proper `i2c_driver` / platform driver would let the kernel bind them by `compatible` string.
- **dht11 timing:** the wait loops have no timeout, so a disconnected sensor can stall the read. Next steps: add timeouts, measure pulses with `ktime_get()`, and disable preemption during the 4 ms bit read.
- **joystick unload:** after `input_unregister_device()` the device should not also be freed with `input_free_device()`.

