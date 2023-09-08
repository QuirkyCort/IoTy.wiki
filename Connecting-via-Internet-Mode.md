In this mode, your IoTy device will connect to an MQTT broker.
The IoTy webpage will connect to the same MQTT broker and download programs to your device through it.

Pro
* Works with any browser.
* Fast program transfer.

Con
* IoTy device must first be configured to connect to your router and the MQTT broker using another mode.
* IoTy device needs to be provided with internet access. This may be problematic in places (eg. schools) where WiFi access may be restricted to authorised devices only.
* Need an MQTT broker.

**Internet Mode (Steps): Configure network**

1. Connect to your IoTy device using Bluetooth or Access Point mode.
2. Open the kebab menu (...3 vertical dots next to the word "Disconnect") and select "Configure Device Network".
3. Fill in your router SSID and password, as well as the host, port, username, and password for your MQTT broker.
4. Click "Ok".

**Internet Mode (Steps): Connect**

1. Restart your ESP32 (...press the reset button); the built-in LED should flash 3 times.
2. Before the 3 flashes complete, press and hold the boot button until the 3 flashes complete and the LED should stay on.
3. If the device network was configured, the LED should start double blinking every 0.5s. After a few seconds, the LED should stay on again.
4. Open https://quirkycort.github.io/IoTy/public/editor.html
5. Open the kebab menu (...3 vertical dots next to the word "Disconnect") and switch "Connection Mode" to Bluetooth.
6. From the kebab menu, select "Connect (Bluetooth)".
7. Select your device and click "Pair".