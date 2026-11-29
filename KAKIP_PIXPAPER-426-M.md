[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

# PIXPAPER-426-M on Kakip (RZ/V2H) — Linux

| Item | Value |
|---|---|
| Board | [Kakip AI SBC](https://www.kakip.ai/) (Renesas RZ/V2H) |
| Tested | kernel 6.1 / Ubuntu 26.04 (`/dev/spidev1.0`) |
| Interface | header SPI + 3 GPIOs on the RZ/V2H pinctrl (`10410000.pinctrl`) |
| Demo source | [pixpaper-426-m-test-kakip.c](https://github.com/open-ep/linux-user-space-examples/blob/master/4.26/mono/spi/pixpaper-426-m-test-kakip.c) — still picture · [video player](https://github.com/open-ep/linux-user-space-examples/tree/master/4.26/mono/spi/video) — partial update |

> Running the panel from the Cortex-M33 instead? See the [Zephyr guide](ZEPHYR-KAKIP-CM33_PIXPAPER-426-M.md) — same wiring.

## 1. Wiring

Power the board off before wiring. The panel is **3.3 V only** — never use a 5 V pin.

<img src="images/wiring/kakip.svg" width="640" alt="Kakip (RZ/V2H) wiring">

| Panel | CN6 pin | SoC signal |
|---|---|---|
| 3V3 | 1 | 3.3 V |
| GND | 9 (any GND) | GND |
| MOSI | 19 | P9_0 / RSPI0 MOSI |
| SCK | 23 | P9_2 / RSPI0 RSPCK |
| CS# | 24 | P9_3 / RSPI0 SSL0 |
| DC# | 29 | P7_4 (gpio line 60) |
| RST# | 31 | P10_7 (gpio line 87) |
| BUSY | 37 | P11_3 (gpio line 91) |

## 2. Enable SPI

The header SPI is bus 1 and is enabled by a device tree overlay that ships on the boot partition. Turn it on once from Linux, then reboot:

```bash
sudo fw_setenv boot_fdt_overlay yes
sudo fw_setenv fdt_overlay_files r9a09g057h48-kakip-rspi0
sudo reboot
```

**Check:** `ls /dev/spidev1.0`.

## 3. Build and run the demo

Works with libgpiod **1.x or 2.x**. The demo includes `common/gpiod_compat.h`, so clone the repo instead of downloading one file:

```bash
sudo apt install -y gcc git make libgpiod-dev
git clone https://github.com/open-ep/linux-user-space-examples.git
cd linux-user-space-examples/4.26/mono/spi
gcc -o epd_test pixpaper-426-m-test-kakip.c -lgpiod
sudo ./epd_test
```

On another SPI node, pass it in the environment: `sudo EPD_SPI_DEV=/dev/spidev0.0 ./epd_test`.

## 4. Expected result

The panel does a full refresh (it flashes) and shows the sample picture, then redraws it every 30 s until you press **Ctrl+C**.

## 5. Show your own picture (mono / grayscale)

```bash
sudo apt install -y python3-opencv
python3 png2bit_426.py your_image.png --mode gray4   # or --mode mono / --mode gray8
gcc -o epd_test pixpaper-426-m-test-kakip.c -lgpiod
sudo ./epd_test gray4                               # same mode as above
```

| Mode | Convert with | Run with | Notes |
|---|---|---|---|
| mono | `--mode mono` | `sudo ./epd_test` | black / white |
| gray4 | `--mode gray4` | `sudo ./epd_test gray4` | 4 gray levels, faster than gray8 |
| gray8 | `--mode gray8` | `sudo ./epd_test gray8` | 8 gray levels |

`png2bit_426.py` resizes any PNG to 800 × 480 (landscape) and always writes `image_output.h` (`-o` is ignored).
The **mode used to convert must match the mode you run** — a mono header is 48 000 bytes, a gray header 384 000 bytes.
The sample `image_output.h` in the repo is **mono**; `gray4` / `gray8` refuse to run on it.

## 6. Play a video (partial update)

The video player drives the panel with partial updates, so it does not flash between frames. Make a clip on your PC with `video2epd.py` (see the [video README](https://github.com/open-ep/linux-user-space-examples/blob/master/4.26/mono/spi/video/README.md)), copy the `.epdv` file to the board, then:

```bash
cd linux-user-space-examples/4.26/mono/spi/video
make pixpaper-426-m-test-kakip-video
sudo ./pixpaper-426-m-test-kakip-video clip.epdv --loop
```

A 15 fps clip plays at about 14.7 fps (68 ms per frame at the default 20 MHz SPI clock).

## Troubleshooting

| Symptom | Fix |
|---|---|
| `/dev/spidev1.0` missing | SPI is not enabled → redo step 2 and reboot. |
| `gpiod_compat.h: No such file` | You downloaded only the `.c`. Build inside the cloned repo (step 3). |
| `image_output.h is not a gray4 image` | Convert the picture again with the same `--mode` you run (step 5). |
| `Error requesting GPIO lines` | Another driver owns P7_4/P10_7/P11_3. `gpioinfo` shows the user. If you rewire, edit `EPD_DC_PIN` / `EPD_RST_PIN` / `EPD_BUSY_PIN` in the `.c`. |
| Runs, but the screen never changes | Check 3V3 and GND first, then that MOSI and SCK are not swapped. |
| Hangs at 100 % CPU, no flashing | BUSY or RST# wire is loose. |

## Contributors

Thanks goes to these wonderful people from open source community:

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
        <td align="center" valign="top" width="14.28%"><a href="https://github.com/wigcheng"><img src="https://avatars.githubusercontent.com/u/7148592?v=4" width="100px;" alt="Wig Cheng"/><br /><sub><b>Wig Cheng</b></sub></a><br /><a href="https://github.com/wigcheng/open-epd/commits?author=wigcheng" title="Code">💻</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

---

