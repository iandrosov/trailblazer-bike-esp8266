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

  ## Test

  ### join the TrailblazerBike network, then:
  
  All IP addresses are example only, for test need to apply actual IPs.
  
  ```
  curl -s http://192.168.4.1/status
  ```
  
  ```
  curl -s -X POST http://192.168.4.1/config -d 'ssid=MyRouter&pass=secret&server=http://192.168.1.10:3000'
  ```

  ```
  sleep 10; curl -s http://192.168.4.1/status   # sta_status=3 means connected; sta_ip is the router IP
  ```
  
  192.168.4.1 only works while joined to the TrailblazerBike network. On the home
  network use sta_ip from /status. If saved router credentials can't connect, the
  AP may be unreachable for up to 30s after boot until the device stops retrying.
