# Status: Runtime WiFi Configuration (branch `ESP8266-web`)

Changes are in `TrailblazerBikeESP8266/TrailblazerBikeESP8266.ino`. The runtime config work below is committed and has been flashed and tested on the device. The AP stability fix is not yet compiled or flashed.

## Goal

The device always runs its own WiFi network (soft-AP) with a web config page. From that page you can set the router WiFi credentials and the bike server URL without reflashing. The device's own network stays up after it joins the router.

## Changes

| Area | Change |
|---|---|
| `:20-30` | Removed the hard-coded SSID and password and the broken `serverName` line (it had an unterminated string and no `;`). Added `apSsid` (`TrailblazerBike`) and `apPassword` (`bike12345`). `serverName` now starts empty and is loaded from LittleFS. |
| `:112-138` | Added the `config_html` form (SSID, password, server URL) and `loadServerName()`, which reads `/server.txt` from LittleFS. |
| `:170-180` | Removed the blocking `while (WiFi.status() != WL_CONNECTED)` loop. Wrong credentials used to stop the server from ever starting. Now `WiFi.mode(WIFI_AP_STA)` + `softAP()` run the device network, and `WiFi.begin()` with no arguments reconnects using the credentials the SDK saved. |
| `:181-208` | New routes: `GET /config` (form), `POST /config` (saves the server URL to LittleFS; sets a `pendingConnect` flag for new credentials) and `GET /status` (STA status, SSID, STA IP, AP IP, server URL). |
| `:223` | `/update` now sets `ledState = state` instead of flipping `ledState`. Before, `loop()` overwrote the pin on every pass, so `/state` did not match what was requested. |
| `:242-246` | `loop()` calls `WiFi.begin(newSsid, newPass)` when `pendingConnect` is set. This runs outside the async TCP callback context, where it would not be safe. |
| `:275-282` | `HTTPClient` now uses `http.begin(WiFiClient&, url)`, so it builds on ESP8266 core 3.x. The POST is skipped when STA isn't connected or `serverName` is empty, so it no longer blocks on an unreachable host. |

## AP stability fix (branch `esp-config`)

**Problem:** before the router was configured, the `TrailblazerBike` AP was unreachable. Pages at `192.168.4.1` didn't load from any client. With one radio, the soft-AP shares the STA channel. When `WiFi.begin()` retries saved credentials that can't connect (stale from an older sketch, or wrong), the STA scans every channel and the AP hops with it, dropping clients.

| Area | Change |
|---|---|
| `setup()` | Prints `Saved SSID:`. Calls `WiFi.begin()` only if a saved SSID exists, and starts the `staStart` timer. |
| `loop()` | If STA hasn't connected within `staTimeoutMs` (30 s), turns off auto-reconnect and calls `wifi_station_disconnect()`, leaving the AP stable on one channel. Saved credentials are kept. `WiFi.disconnect()` is avoided because on ESP8266 it erases them. |
| `loop()` (`pendingConnect`) | A new `/config` re-enables auto-reconnect and restarts the 30 s timer. |

After a successful connection the timer is cleared, so a later router outage still auto-reconnects (the AP may hop channels while it does). Reboot or re-submit `/config` to retry after a timeout.

## Split WiFi and server config (branch `esp-config`)

| Route | Change |
|---|---|
| `POST /config` | WiFi only. Returns 400 if `ssid` is empty; no longer touches the server URL. |
| `GET/POST /sconfig` | New. Form prefilled with the current server URL (`%SERVER%` template); POST saves to `/server.txt`. |
| Both pages | Link to each other, `/status`, and `/`. |

## How it works

| Piece | Mechanism |
|---|---|
| Device's own network | `WIFI_AP_STA` mode; always reachable at `192.168.4.1` |
| Router network | Connected at the same time as the device network |
| WiFi credentials storage | The ESP8266 SDK saves them to flash (`WiFi.persistent(true)` default) |
| `serverName` storage | LittleFS file `/server.txt` (built into the ESP8266 core, so no new dependency) |

Flow: join the `TrailblazerBike` network, open `http://192.168.4.1/config` and submit the form. The device joins the router and can be reached at `192.168.4.1` and at its router IP.

## Before flashing

- **Pick a flash size that includes a file system**, e.g. `4MB (FS:2MB OTA:~1019KB)`, under Tools → Flash Size. Without one, LittleFS cannot mount and `serverName` will not be saved. WiFi credentials still save either way.
- **Create `TrailblazerBikeESP8266/secrets.h`** from `secrets.example.h` and set `AP_PASSWORD` (minimum 8 characters). `secrets.h` is gitignored.

## Caveats

- **Channel lock:** with a single radio, the soft-AP switches to the router's channel when STA connects, so clients on `192.168.4.1` drop briefly and reconnect. If STA can't connect, the AP is unstable for up to 30 s after boot until the timeout stops STA.
- **No authentication:** `/config` has none. If the device joins a shared network, add HTTP basic auth with `request->authenticate(user, pass)`.

## Known issues not addressed

- GPIO4 (`:134`) uses `INPUT` with no pull-down. The ESP8266 has no internal pull-down on that pin, so add an external 10k to GND if the button input floats.
- `moveForward()` (`:86`) is called in the page JS but is not defined.
- GPIO2 is the NodeMCU onboard LED, which is active-low, so "On" shows the LED off.

## Test

```bash
# Join the TrailblazerBike network, then:
curl -s http://192.168.4.1/status
curl -s -X POST http://192.168.4.1/config  -d 'ssid=MyRouter&pass=secret'
curl -s -X POST http://192.168.4.1/sconfig -d 'server=http://192.168.1.10:3000'
sleep 10; curl -s http://192.168.4.1/status   # sta_status=3 means connected; sta_ip is the router IP

# Existing endpoints (via either IP):
curl -v --connect-timeout 5 http://<ESP_IP>/state             # "0" or "1"
curl -v --connect-timeout 5 "http://<ESP_IP>/update?state=1"  # "OK"
```

### Troubleshooting

| Symptom | Cause |
|---|---|
| Ping fails | WiFi or subnet problem: 5 GHz-only network, wrong password, guest network or client isolation |
| Ping works, port 80 refused | Server not running: stale firmware or setup didn't finish |
| curl works, browser fails | macOS Local Network privacy (System Settings → Privacy & Security → Local Network), or the VPN blocking LAN access |
| AP pages don't load for ~30 s after boot | STA retrying saved credentials; wait for `STA connect failed; AP only` on serial |
| `192.168.4.1` fails while on the home WiFi | `192.168.4.1` is only reachable when joined to `TrailblazerBike`; on the home LAN use `sta_ip` from `/status` |

Serial monitor: `screen /dev/cu.usbserial-XXXX 115200`. It prints `AP IP:` at boot.

## Next

Compile and flash the AP stability fix, then verify: after boot with unreachable saved credentials, serial shows `STA connect failed; AP only` and `http://192.168.4.1/config` loads.
