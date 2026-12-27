# TV Backlight

Local-only DIY ambilight for a 43" TV. No cloud. Colours follow what is on screen.

Tickets are tracked on JoTree under the key `TVB`. Put the ticket key in every commit message.

## How it works

- Windows laptop runs HyperHDR 22.0.0 in System Screen Capture mode, so no HDCP problem.
- HyperHDR sends colours over the network to an ESP32 running WLED.
- ESP32 drives a 3 m WS2812B strip (60 LED/m, 179 LEDs in the layout) around the TV bezel.
- A TTP223 touch pad on the ESP32 toggles the strip on and off.

## Hardware

| Part | Notes |
|---|---|
| WS2812B strip | 3 m, 60 LED/m, 5 V |
| ESP32 (30-pin WROOM) | WLED, data on GPIO2, touch pad on GPIO13 |
| SMPS | 5 V, label reads 40 A |
| 1000 uF capacitor | across the strip +5 V and GND |
| ~330 ohm resistor | in series on the data line |
| TTP223 touch module | WLED button mode "Push inverted" |

All grounds are common: SMPS, strip, ESP32, touch pad.

## HyperHDR

`hyperhdr/led-layout.json` is the exported LED layout (179 zones). Import it under LED Hardware, LED Layout, Generated/Current LED Configuration.

Settings in use: Infinite Interpolator smoothing at 150 ms and 50 Hz, anti-flicker on, colored backlight off.

## Known issues

See the open tickets on the TVB board: black scenes keep the strip dimly lit, colour tuning, and hardening the power wiring.
