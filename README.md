# trailblazer-bike-esp8266
Trailblazer Bike project IoT Sketch app for NodeMCU ESP8266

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
