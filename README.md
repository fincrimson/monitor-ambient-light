# Monitor ambient light

A DIY backlight for a 27" monitor that follows what's on the screen. [HyperHDR](https://github.com/awawa-dev/HyperHDR) on the PC samples the screen edges and sends the colours over Wi-Fi to [WLED](https://kno.wled.ge/) on an ESP8266, which drives a WS2812B strip on the back of the monitor.

**Status: design stage.** The wiring and simulator are here; the physical build hasn't been finished or tested yet. The ESP8266 runs stock WLED with the settings in [`firmware/`](firmware/), so there is no custom sketch.

![Wiring diagram](wiring/bias-light-wiring.png)

## What's here

| Path | What it is |
|---|---|
| [`wiring/`](wiring/) | Wiring diagram (PNG and SVG) with build order and notes |
| [`firmware/`](firmware/) | ESP8266 side: how to flash WLED, plus the settings for this build |
| [`simulation/bias-light-sim.html`](simulation/bias-light-sim.html) | Preview of the glow, LED order and estimated current draw. Download it and open it in a browser. |

## Parts

| Part | Notes |
|---|---|
| NodeMCU ESP8266 | The diagram shows a USB-C version with an onboard OLED |
| WS2812B strip, 5 V, 60 LED/m | About 1.8 m, 106–110 LEDs for a 27" 16:9 monitor |
| 5 V 4 A adapter | Plus a matching DC jack or USB-C breakout |
| 1000 µF capacitor, 10 V or higher | Across 5 V and GND at the start of the strip |
| 330 Ω resistor | In the data line, close to DIN |
| Wire | 0.75 mm² for the 5 V and GND rails |
| 1N4148 diode | Optional, only if the strip flickers (see the diagram) |

## Planned setup

1. Flash WLED to the NodeMCU and load the settings, following [`firmware/README.md`](firmware/README.md).
2. Check the adapter's voltage and polarity with a multimeter before connecting anything.
3. Wire it as in the diagram. All grounds must be tied together.
4. Set your actual LED count in WLED and check the colours before connecting HyperHDR.
5. In HyperHDR, add the WLED device by its IP address and match the LED layout to the strip.

The simulator leaves an 8-LED gap for the stand, which gives 106 LEDs. The diagram uses about 110 for a full loop. Count what you actually install and use that number in both WLED and HyperHDR.
