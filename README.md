# ESP8266-AP-Mode-4-Channel-WebServer

A simple ESP8266 project to control 4 GPIO pins (like LEDs or relays) using a web server. This project runs in **Access Point (AP) mode**, meaning the ESP8266 hosts its own Wi-Fi network. You can connect to it directly with your phone or laptop to control devices without needing an external router.

---

## 🚀 Features

* **Standalone Wi-Fi Network:** Creates its own Wi-Fi Access Point (SSID: `Mr.lonely`).
* **Static IP:** Configured with a static IP (`192.168.212.70`) for a reliable connection.
* **Web-Based Control:** Serves a simple, mobile-friendly HTML page to toggle 4 channels.
* **Real-time Status:** The webpage reflects the current state (ON/OFF) of each device.
* **4-Channel Control:** Manages 4 separate GPIO pins (D5, D6, D7, D8).

---

## Hardware Requirements

* **ESP8266 Board:** Any ESP8266-based board (e.g., NodeMCU, Wemos D1 Mini).
* **Devices to Control:** 4x LEDs, a 4-channel relay module, or any other components you want to control.
* **Jumper Wires**

---

## 🔧 How to Use

1.  **Clone or Download:** Get the `.ino` file from this repository.
2.  **Open in Arduino IDE:** Open the sketch in your Arduino IDE.
3.  **Install ESP8266 Core:** Make sure you have the ESP8266 board manager installed. Go to `File > Preferences` and add this URL to "Additional Boards Manager URLs":
    ```
    [http://arduino.esp8266.com/stable/package_esp8266com_index.json](http://arduino.esp8266.com/stable/package_esp8266com_index.json)
    ```
    Then, go to `Tools > Board > Boards Manager...`, search for `esp8266`, and install it.
4.  **Select Board:** Choose your specific ESP8266 board (e.g., "NodeMCU 1.0 (ESP-12E Module)") from the `Tools > Board` menu.
5.  **Upload:** Connect your board and upload the sketch.
6.  **Connect to the AP:** On your phone or laptop, scan for Wi-Fi networks. Connect to the network with the SSID **`Mr.lonely`** and the password **`Antony....`**.
7.  **Open Browser:** Once connected, open a web browser and navigate to the static IP address:
    ```
    [http://192.168.212.70](http://192.168.212.70)
    ```
8.  **Control:** You will see the web interface and can now toggle the four devices.

---

## ⚙️ Configuration

You can easily change the project settings at the top of the `.ino` file:

### Wi-Fi AP Credentials
```c

/* Put your SSID & Password */
const char* ssid = "Mr.lonely";  // Enter SSID here
const char* password = "Antony...."; //Enter Password here
```
## Static IP Configuration
```
/* Put IP Address details */
IPAddress local_ip(192,168,212,70);
IPAddress gateway(192,168,212,70);
IPAddress subnet(255,255,255,0);
```
## GPIO Pin Mapping

```
uint8_t LED1pin = D5; // TubeLight 1
uint8_t LED2pin = D6; // TubeLight 2
uint8_t LED3pin = D7; // Fan 1
uint8_t LED4pin = D8; // Fan 2
```

