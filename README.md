# Keight hardware reference
Everything you need to write custom firmware for Keight: MCU, parts, pin map and expansion header.
Use it to build a synth, a MIDI controller, a game console or anything else these parts can do.

## Components

- **8 tactile switches.** One GPIO each, active-low, use the internal pull-up.
- **Encoder.** Quadrature A/B plus a push switch. Active-low switch, internal pull-ups.
- **OLED.** 128×32 SSD1306 on I2C1.
- **Line out.** PCM5102 I2S DAC, stereo signed 16-bit, 48 kHz.
- **Pad LEDs.** Eight SK6812 MINI-E, one under each pad, single data wire on GP13. Color order GRB, WS2812 timing.

## MCU

- MCU module is a Waveshare RP2350-Zero: RP2350A, 4 MB flash, USB for power and programming.
- Pico SDK board name: `waveshare_rp2350_zero`.


## Pin map

| Signal         | GPIO | Used as                                         |
| -------------- | ---- | ----------------------------------------------- |
| Pad 1          | GP14 | GPIO in, pull-up, active-low                    |
| Pad 2          | GP3  | GPIO in, pull-up, active-low                    |
| Pad 3          | GP2  | GPIO in, pull-up, active-low                    |
| Pad 4          | GP1  | GPIO in, pull-up, active-low                    |
| Pad 5          | GP7  | GPIO in, pull-up, active-low                    |
| Pad 6          | GP6  | GPIO in, pull-up, active-low                    |
| Pad 7          | GP5  | GPIO in, pull-up, active-low                    |
| Pad 8          | GP4  | GPIO in, pull-up, active-low                    |
| Encoder A      | GP12 | GPIO in, pull-up                                |
| Encoder B      | GP9  | GPIO in, pull-up                                |
| Encoder switch | GP8  | GPIO in, pull-up, active-low                    |
| OLED SDA       | GP10 | I2C1 SDA                                        |
| OLED SCL       | GP11 | I2C1 SCL                                        |
| LED data       | GP13 | PIO (SK6812 data)                               |
| I2S data       | GP15 | PIO (I2S DIN)                                   |
| I2S BCK        | GP28 | PIO (I2S BCK)                                   |
| I2S LRCK       | GP29 | PIO (I2S LRCK)                                  |
| Header GP0     | GP0  | Free. UART0 TX, I2C0 SDA, SPI0 RX, PWM 0A       |
| Header GP26    | GP26 | Free. ADC0, UART1 TX, I2C1 SDA, SPI1 SCK, PWM 5A |
| Header GP27    | GP27 | Free. ADC1, UART1 RX, I2C1 SCL, SPI1 TX, PWM 5B |


## Expansion header

Five through-hole pads under the shell, offered if you want to build hardware on top of Keight. 

- **3.3V** and **GND**
- **GP26** and **GP27** — GPIO, analog in (ADC0 / ADC1), I2C, or UART.
- **GP0** — (UART0 TX / I2C0 SDA among other functions).

## Loading your firmware

This writes `my_firmware.uf2` and keeps it selected after you unplug:

```cmake
pico_add_extra_outputs(my_firmware)
pico_set_binary_version(my_firmware MAJOR 2)
```

The first time, hold BOOT, plug in USB, and copy the UF2 onto the `RP2350` drive. 

Once your firmware is running, reload via command line alone:

```bash
picotool load -f -x my_firmware.uf2
```

## Restoring factory Keight

The file to copy is [keight-restore.uf2](keight-restore.uf2) in this repository. Download it before you unplug.

1. Unplug the Keight. 
2. Hold BOOT, plug in USB, and release BOOT. A drive named `RP2350` appears.
3. Copy `keight-restore.uf2` onto that drive. 
4. Unplug the Keight once more. The OLED now shows `Restore`.
5. In Google Chrome, open https://keight.com/update/ and choose **Connect**, then **Update to latest firmware**.  The screen says `Updating` until the page reports the device is rebooting, then `Done`. 
6. Uplug the Keight, and plug it again.