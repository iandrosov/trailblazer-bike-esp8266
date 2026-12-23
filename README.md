# trailblazer-bike-esp8266
Trailblazer Bike project is an IoT Sketch app for NodeMCU ESP8266, intended to build a device to work with [virtual-velo](https://github.com/iandrosov/virtual-velo) application.

## Overview
To work with ESP8266/NodeMCU type of devices requires a different developer environment from typical web apps programming. The [Arduino  IDE](https://docs.arduino.cc/software/ide/) was used for this project. For more details on how to set up the developer environment and deploy code to ESP8266 reference this blog [IoT Journey With NodeMCU - Setup for development](https://iandrosov.github.io/IoT-NodeMCU-Heroku-Part0) for reference. There are many other published documents on the same topic as well as AI harness or agents such as OpenCode, Codex or ClaudeCode will be very helpful with getting started.

The Web server part of this project is only relevant to use for device connectivity and testing. Otherwise that main web interface has no other operational purpose, only as helper for debugging & testing. 

## Circuit Schematic
List of parts
* NodeMCU/ESP8266 board
* 5 mm LED
* 330 Ohm resistor
* 10k Ohm resistor
* Push Button Switch
* Breadboard
* Jumper wires connectors

Electronic circuit diagram followed by actual board images for illustration what real build may look like.

![circuit diagram](docs/circuit.png)

Real Board images assembled on a small breadboard

![NodeMCU1](docs/IMG_0691.JPG)
![NodeMCU2](docs/IMG_0692.JPG)
![NodeMCU3](docs/IMG_0693.JPG)

This is another detailed schematic illustration borrowed from [Random Nerd Tutorials](https://randomnerdtutorials.com/esp32-esp8266-web-server-physical-button)

![esp8266-physical-button](docs/ESP8266-NodeMCU.png)

## Build
To build this device for development and testing NodeMCU provides a good starting point. Mainly because it is already has small board with ESP8266 and USB connector for easy power and connection to development machine. Using a standard bread-board for development & testing the circuits with connectivity is a first step to start. 

## Before flashing

  - Pick a flash size that includes a file system, e.g. 4MB (FS:2MB OTA:~1019KB), under
    Tools → Flash Size. Without one, LittleFS can't mount and the server URL won't be
    saved. The Wi-Fi credentials still save either way.
  - Copy TrailblazerBikeESP8266/secrets.example.h to secrets.h and set AP_PASSWORD
    (min 8 chars). secrets.h is gitignored.

  Not changed

  - GPIO4 (:134) still has no pull-down. The ESP8266 has no internal pull-down on that
    pin, so add an external 10k to GND if the button input floats.
  - moveForward() (:86) is still undefined in the page JavaScript.

## Routes

Reachable at `http://192.168.4.1` while joined to the `TrailblazerBike` network, or at
`sta_ip` (from `/status`) on the home network.

| Route | Method | Purpose | Parameters |
|---|---|---|---|
| `/` | GET | Bike control page (GPIO2 LED toggle) | |
| `/config` | GET | WiFi config form | |
| `/config` | POST | Save router WiFi credentials and reconnect | `ssid` (required), `pass` |
| `/sconfig` | GET | Server URL form, prefilled with the current value | |
| `/sconfig` | POST | Save bike server URL to LittleFS (empty value clears it) | `server` (required) |
| `/status` | GET | Plain-text STA status, SSID, STA IP, AP IP, server URL | |
| `/state` | GET | Output pin state, `0` or `1` | |
| `/update` | GET | Set output pin state | `state` = `0` or `1` |

The `/config` and `/sconfig` pages link to each other, `/status`, and `/`.

## Setup

1. Join the `TrailblazerBike` network (password from `secrets.h`).
2. Open `http://192.168.4.1/config`, set the router SSID and password.
3. Open `http://192.168.4.1/sconfig`, set the bike server URL, e.g. `http://192.168.0.149:3000`.
4. Check `http://192.168.4.1/status`: `sta_status=3` means connected; `sta_ip` is the router IP.

## Test

IP addresses are examples; use your actual IPs.

```bash
curl -s http://192.168.4.1/status
curl -s -X POST http://192.168.4.1/config  -d 'ssid=MyRouter&pass=secret'
curl -s -X POST http://192.168.4.1/sconfig -d 'server=http://192.168.1.10:3000'
sleep 10; curl -s http://192.168.4.1/status
```

192.168.4.1 only works while joined to the TrailblazerBike network. On the home
network use sta_ip from /status. If saved router credentials can't connect, the
AP may be unreachable for up to 30s after boot until the device stops retrying.

## Troubleshooting

### Bike server unreachable (`Error code: -1` on serial)

`-1` means the ESP8266 could not open a connection to the server URL. Each failed
POST blocks `loop()` for several seconds, so hardware button presses are missed and
the button seems to need many clicks.

Test from another machine on the same network:

```bash
curl -X POST -d forward http://<server-ip>:3000/forward
```

### Linux (Mint/Ubuntu) server setup

1. Confirm the server's LAN IP:

   ```bash
   hostname -I
   ```

2. Check the server listens on all interfaces, not only localhost:

   ```bash
   ss -tlnp | grep 3000
   ```

   | Output | Meaning |
   |---|---|
   | `127.0.0.1:3000` or `[::1]:3000` | Localhost only; bind to `0.0.0.0` (e.g. `app.listen(3000, '0.0.0.0')`) |
   | `0.0.0.0:3000` or `*:3000` | Reachable from the network |

3. Check the firewall (ufw):

   ```bash
   sudo ufw status verbose
   ```

   If `Status: active` with `deny (incoming)`, allow the LAN on port 3000:

   ```bash
   sudo ufw allow from 192.168.0.0/24 to any port 3000 proto tcp
   sudo ufw status numbered        # verify the rule
   ```

   Adjust `192.168.0.0/24` to your network. Mint's Firewall Configuration app
   (`gufw`) edits the same rules.

4. Test locally using the LAN IP (not `localhost`), then from another machine:

   ```bash
   curl -X POST -d forward http://<server-ip>:3000/forward
   ```

   Works locally but not remotely: firewall (step 3) or router guest
   network / client isolation.

5. Point the device at the server:

   ```bash
   curl -s -X POST http://<sta_ip>/sconfig -d 'server=http://<server-ip>:3000'
   ```

### Other

| Symptom | Cause |
|---|---|
| curl works, browser fails (macOS) | Local Network privacy (System Settings → Privacy & Security → Local Network), or a VPN blocking LAN access |
| `192.168.4.1` fails while on home WiFi | Only reachable when joined to `TrailblazerBike`; use `sta_ip` |
| AP pages don't load for ~30 s after boot | STA retrying saved credentials; wait for `STA connect failed; AP only` on serial |
