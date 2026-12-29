# ESP8266 firmware

The NodeMCU runs stock [WLED](https://github.com/wled/WLED), so there is no custom sketch to compile. This folder has the settings for this build.

**Not tested on hardware yet.** The setting names in `wled-config.json` were checked against the WLED 16.0.1 and 16.1.0 source code, but the file hasn't been loaded onto a real board.

## 1. Flash WLED

1. Leave the 5 V adapter unplugged and the strip's data wire disconnected. The data pin (RX) is shared with USB.
2. Connect the NodeMCU to the PC with a USB data cable.
3. Open [install.wled.me](https://install.wled.me) in Chrome or Edge, choose the latest stable version, and install it. If no serial port shows up, install the driver for the board's USB chip (usually CH340 or CP2102).

## 2. Connect it to Wi-Fi

1. Join the `WLED-AP` network (password `wled1234`) and open `http://4.3.2.1`.
2. In **Config > WiFi Setup**, enter your Wi-Fi details, change the default access point password, and save.
3. Rejoin your normal Wi-Fi and find the board's IP address in the WLED app or your router.

## 3. Load the settings

Run this from the `firmware` folder, with your board's address in place of `WLED-IP`. It works in PowerShell on Windows 10 or later. On Linux or macOS, use `curl` instead of `curl.exe`.

```
curl.exe -X POST "http://WLED-IP/json/cfg" -H "Content-Type: application/json" --data-binary "@wled-config.json"
```

WLED should answer `{"success":true}`. Check the result in **Config > LED Preferences**.

> Don't use WLED's "Restore configuration" button for this file. That replaces the whole configuration, including the saved Wi-Fi network name. The command above changes only the settings listed here.

You can also enter them by hand in **LED Preferences**:

| Setting | Value |
|---|---|
| LED type | WS281x |
| GPIO | 3 (labelled RX) |
| Colour order | GRB |
| Length | 110, or the number you installed |
| Skip first LEDs | 0 |
| Maximum current | 3500 mA |

If your LED count isn't 110, change both `total` and `len` in the file. If you add the optional sacrificial pixel from the wiring diagram, set `skip` to 1 and leave the count alone, because WLED adds the skipped LED itself.

## 4. Before connecting HyperHDR

Unplug USB, connect the strip as in the [wiring diagram](../wiring/bias-light-wiring.png), and power up from the 5 V adapter. Set a solid red, then green, then blue in WLED. If the colours are swapped, change the colour order. Then add the board in HyperHDR by its IP address.

The board's OLED stays blank, because the standard WLED build doesn't drive it.
