# Halixon Solis Modbus Data Logger - Introducing the HAL-100

A data logger for the Solis Inverter that allows you to send data to Home Assistant via MQTT for realtime monitoring whilst keeping your existing data logger for remote configuration and SolisCloud.

See the [Wiki](https://github.com/bretmac/halixon-solis-modbus/wiki) and take part in the [Discussions](https://github.com/bretmac/halixon-solis-modbus/discussions).  Your feedback is appreciated.

![image](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/86cea2ff-dac8-430c-b084-92027842754d)

## Why the HAL-100?

There are numerous Solis Data Logger projects out there, so why choose the HAL-100?

Here are a few key features to whet your appetite:

- It's a single board solution.  No fragile connections.  No masses of wires.  Plug in a data cable, a Micro USB Power Supply and that's it.  Really.

- The prototype PCB is tiny:
  
![PXL_20230827_132815711](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/e72f43f9-5c7e-43f8-82d5-1380596a6228)

It has to grow a little larger, of course, in order to accomodate holes for mounting into an enclosure, for example.  However, the board pictured above is a fully functional prototype (*see Features and Roadmap) and can be used as-is.

- The HAL-100 aims to be simple to install, setup and configure.

- It is tested!  Development has had a strong focus on unit testing.

- It is low power.   The device only consumes around 1W of power.

- You choose the data polling interval.  Say goodbye to the SolisCloud **five minute** updates.  The prototype is sending sensor data every five **seconds**.

- Automatic Inverter time setting.  Never set your inverter time again!

- Seemlessly works with SolisCloud and Solis logger, if you wish.

- Sends JSON sensor data to Home Assistant via its MQTT Broker.

- Any potential Cloud security issues disappear - you can enjoy local telemety without exposing your system to the internet.

- Over-the-Air firmware updates (in development).  No need to reflash with your computer.

- Configured from your phone or PC with a small built-in web page.  No app to install, and nothing is loaded from the internet.

## Setting up the HAL-100

On first power-up the HAL-100 has no Wi-Fi details, so it starts its own Wi-Fi network called `HAL100-<serial number>`.  Join it with the setup key supplied with the device, then open `http://192.168.4.1/` in a browser.

If you are using a phone:

- **Turn off mobile data while you set the device up.**  The HAL-100's setup network has no internet connection, so many phones quietly send web pages over mobile data instead and the setup page never loads.  Alternatively, when the phone warns that the network has no internet, choose "Stay connected" or "Use this network anyway".
- **Type the whole address, including `http://`.**  Some browsers try `https://` first, and the page then never loads.

The setup page asks for:

- your Wi-Fi network name and password
- automatic (DHCP) or a fixed IP address
- an administrator password, used to log in to the device later

Save, and the device restarts and joins your network.  To get back to the setup page later, for example after changing your Wi-Fi password or forgetting the administrator password, press the boot button within 10 seconds of powering the device on.  Your other settings are kept.

To start again from scratch, use "Restore factory defaults" on the setup page or on the Device tab.  It erases every setting and the administrator password, and the device returns to first-boot setup.

## The web interface

Once the HAL-100 is on your network, browse to its IP address and log in with the administrator password.  The page works on phones and on desktop browsers, and has three tabs:

- **Status**: how the device is doing, including the reason for the last restart, the Wi-Fi signal and drop-outs, whether MQTT is connected, the device time and the last time sync, and free memory.
- **Settings**: everything you can configure (see the table below).
- **Device**: the device log, log levels, a Restart button, changing the administrator password and restoring factory defaults.

<p align="center">
  <img src="screenshots/login.png" alt="Login page" width="45%">
  &nbsp;
  <img src="screenshots/panel-status.png" alt="Status panel showing serial number, firmware and ESP-IDF versions, partitions, last restart, uptime, IP address, Wi-Fi network, signal, channel and drop-outs, MQTT connection, device time, last time sync, free internal RAM with the lowest since start-up, free PSRAM and the log buffer" width="45%">
</p>

Everything that used to be hard-coded can now be set from the browser, on the Settings tab:

Panel | What you can set
---|---
Wi-Fi network | Network name and password
IP address | Host name, DHCP or a fixed IP address, subnet mask, gateway and DNS
Data logger serial port | Baud rate, parity and stop bits for the RS485 bus to your Solis data logger
Inverter serial port | Baud rate, parity and stop bits for the RS485 bus to the inverter
MQTT | Broker address (`mqtt://` or `mqtts://`), user name, password, an optional CA certificate for `mqtts://`, quality of service and retain, plus the topics for the data logger capture and the diagnostics output
Time | Time server, time zone (pick from a list of common zones, or type any POSIX time zone string), and whether the HAL-100 keeps the inverter clock correct
Inverter polling | How often the inverter is read, and the MQTT topic for the readings
Modbus filter | Which inverter (Modbus server id) the data logger may talk to
The Device tab holds:

Panel | What it does
---|---
Log | The recent device log, following new lines as they arrive
Log levels | How much each part of the firmware logs.  Kept after a restart.  Useful when diagnosing a problem.
Restart | Restarts the device without changing any setting
Change administrator password | A new administrator password (the current one is needed)
Restore factory defaults | Erase every setting and return to first-boot setup.  You must type `RESET` and enter the administrator password first.

To use MQTT over TLS, give the broker address as `mqtts://host:8883`.  For a public broker with a certificate from a well-known authority, that is all: the HAL-100 checks it against a built-in list of trusted root certificates.  For your own broker (for example Mosquitto with a certificate you made yourself), also paste the PEM text of the CA certificate that signed it (the part from `-----BEGIN CERTIFICATE-----` to `-----END CERTIFICATE-----`) into the MQTT panel.  If your broker certificate is for an IP address, use that address in the broker field.

The HAL-100 also publishes `online` to `<diagnostics topic>/status` when it connects to the broker (for example `/halixon/diagnostics/status`), and the broker publishes `offline` there if the device drops off.  Both are retained.  In Home Assistant, use this as the availability topic for the HAL-100's sensors.

Saved passwords are never shown again; the page only says whether one is set.  Saving restarts the device so every change takes effect.  After five wrong passwords in a row, logins are refused for a while.  You are logged out automatically after 15 minutes without use, and a login lasts 8 hours at most, however busy it is.  Up to four logins can be active at once.

<details>
<summary>All the panels</summary>

<p align="center">
  <img src="screenshots/panel-wifi-network.png" alt="Wi-Fi network panel" width="45%">
  &nbsp;
  <img src="screenshots/panel-ip-address.png" alt="IP address panel" width="45%">
</p>
<p align="center">
  <img src="screenshots/panel-data-logger-serial-port-rs485.png" alt="Data logger serial port panel" width="45%">
  &nbsp;
  <img src="screenshots/panel-inverter-serial-port-rs485.png" alt="Inverter serial port panel" width="45%">
</p>
<p align="center">
  <img src="screenshots/panel-mqtt.png" alt="MQTT panel, including data logger capture and diagnostics" width="45%">
  &nbsp;
  <img src="screenshots/panel-time.png" alt="Time panel" width="45%">
</p>
<p align="center">
  <img src="screenshots/panel-inverter-polling.png" alt="Inverter polling panel" width="45%">
  &nbsp;
  <img src="screenshots/panel-modbus-filter.png" alt="Modbus filter panel" width="45%">
</p>
<p align="center">
  <img src="screenshots/panel-log.png" alt="Log panel on the Device tab, with the Follow and Refresh controls" width="45%">
  &nbsp;
  <img src="screenshots/panel-log-levels.png" alt="Log levels panel on the Device tab, with a level for each part of the firmware" width="45%">
</p>
<p align="center">
  <img src="screenshots/panel-restart.png" alt="Restart panel on the Device tab" width="45%">
</p>
<p align="center">
  <img src="screenshots/panel-change-password.png" alt="Change administrator password panel" width="45%">
  &nbsp;
  <img src="screenshots/panel-restore-factory-defaults.png" alt="Restore factory defaults panel, with the button disabled until RESET is typed" width="45%">
</p>

</details>

<details>
<summary>The whole page on a desktop browser and on a phone</summary>

<p align="center">
  <img src="screenshots/status-desktop.png" alt="The Status tab on a desktop browser" width="62%">
</p>
<p align="center">
  <img src="screenshots/settings-desktop.png" alt="The Settings tab on a desktop browser" width="62%">
  &nbsp;
  <img src="screenshots/settings-phone.png" alt="The Settings tab on a phone" width="30%">
</p>
<p align="center">
  <img src="screenshots/device-desktop.png" alt="The Device tab on a desktop browser" width="62%">
  &nbsp;
  <img src="screenshots/device-phone.png" alt="The Device tab on a phone" width="30%">
</p>

</details>

## Features and Roadmap

The current firmware is version 0.0.5, built with ESP-IDF v6.1.1.


Feature|Description|Status
---|---|---
ESP-IDF Framework Upgrade|The firmware is built with ESP-IDF v6.1.1 (released 16 November 2026), the latest stable version, up from v5.1.2 which was past its support period.  It brings current security fixes and the newer cryptography interface that the planned device identity and encrypted updates will use.|Complete.  The MQTT client and JSON library are now separately installed components, the administrator password is hashed through the new cryptography interface (passwords stored by the earlier firmware still work), and the serial driver and compiler changes are done.  The unit tests pass on the new version, and it has run on a live installation with a real inverter for over a week with no problems.<br><br>TLS 1.3 is enabled alongside TLS 1.2 and works (see Secure MQTT).<br><br>Required for V1.0
Configuration|A small, responsive web page built into the device, used from a phone or PC.  Log in with the administrator password to change any setting (see [The web interface](#the-web-interface)).  Plain HTML, CSS and JavaScript with no external dependencies.|Implemented and tested on a development board: login, saving settings, a fixed IP address, changing the password, the lockout after failed logins, the automatic logout after 15 minutes without use, and the 8 hour maximum login length (tested over a full 8 hours with a login that was in constant use).<br><br>Required for V1.0
Initial Setup|On first boot, or when the boot button is pressed within 10 seconds of startup, the device starts its own Wi-Fi access point.  Connect with your phone or PC to enter the Wi-Fi details, a fixed IP address if you want one, and the administrator password.|Implemented and tested on a development board, including the boot button on an already configured device.<br><br>The serial number and setup key are still test values until factory programming is in place.<br><br>Required for V1.0
Restore Factory Defaults|A button on the setup page and on the Device tab that erases all settings and returns the device to first-boot setup.  The button only works once `RESET` has been typed, and the settings page also asks for the administrator password.|Implemented and tested on a development board.<br><br>Required for V1.0
Modbus Client Interface|This interface allows a client to connect, via the Modbus Switch (see below), to send requests to the inverter.|Complete.<br><br>Baud rate, parity and stop bits are now configurable.
Modbus Server Interface|This interface connects to the inverter(s) to allow requests from the device itself, or from the Client Interface, to send requests to the inverter.|Complete.<br><br>Baud rate, parity and stop bits are now configurable.
Modbus Switch|The modbus switch allows multiple clients to access the server-side modbus.  This allows, for example, an S3 Wi-Fi stick to access the inverter and also the internal firmware to access the inverter.|Completed
Modbus Filter V1|The S3 data logger requires a lot of modbus time every five minutes as it scans for server IDs 1 thru 10.  This causes an unwanted blocking effect on the internal logger.  This component filters out invalid requests and requests for any server ID other than the configured one (1 by default).|Complete.<br><br>The allowed server ID is configurable, and a changed ID is picked up after the restart.  A later version will become a firewall between the data logger and the inverter, for example to block write commands.
Inverter Time Setter|The device synchronises its time from an internet time server.  Inverter time drift is checked and corrected as required.|90% Complete.<br><br>The time server and time zone are configurable, and time setting can be switched off.<br><br>Requires further logic to detect transition to and from Daylight Savings Time to correct the inverter's time straight away.
Sensor MQTT Output|The device consists of an internal logger that requests data from the inverter and produces a JSON output and publishes to an MQTT broker.|80% Complete<br><br>The broker, credentials, topic and polling interval are configurable.<br><br>Requires some further analysis to break out sensor groups into their own topics; for example many systems will not require three phase data, and not all systems have batteries.
Secure MQTT (TLS)|Connect to the MQTT broker over TLS (`mqtts://`), checking the broker against a CA certificate you supply, or against the built-in list of trusted root certificates.|Implemented and tested on a development board against a local Mosquitto broker and the public broker `broker.emqx.io`, by host name and by IP address.  Public brokers work without pasting anything; for your own broker, paste the PEM certificate of the authority that signed its certificate.  The device refuses a broker whose certificate does not match the CA or the address.  Plain `mqtt://` still works.<br><br>A setting lets you turn the certificate check off for testing.  The connection is still encrypted, but the device no longer checks who it is talking to, so it is not recommended.<br><br>TLS 1.3 is enabled, with TLS 1.2 kept as a fallback.  Against a local Mosquitto 2.1.2 broker the device negotiates TLS 1.3, and against a TLS 1.2 only server it falls back to TLS 1.2.  TLS 1.3 has not yet been tried against `broker.emqx.io`.  Not yet tested: expired certificates, and pasting a chain of several certificates.<br><br>Required for V1.0
Client Eavesdropper|This component allows any traffic from the client interface (e.g. A Solis logger) to be intercepted and sent as JSON via MQTT.  This has been very useful during development.  It can be used to create a dashboard containing the exact snapshots that the Solis logger see every five minutes.|Needs more work, but works very well in its current form.<br><br>The MQTT topic is configurable.<br><br>Each register range probably needs to be published to a unique topic.  Generic "start address", "register count", raw data, etc should be added.  This will be very useful for when end users start testing the device with their own inverters so the logger behaviour can be understood.
Diagnostics MQTT Output|The device produces lots of diagnostic data at a configurable interval (see dashboard below). The data is published as JSON to the MQTT broker.|Complete.<br><br>The topic and interval are configurable, and publishing can be switched off.
Over-the-Air Firmware Updates|The device retrieves new firmware versions from an internet server.  The status page shows which firmware slot is running and the version in each slot.|Proof of concept complete.  The update code is switched off in the current firmware, and will be tested on ESP-IDF v6.1.1.<br><br>Required for V1.0
Signed Firmware and Encryption|Only firmware signed by Halixon can be installed (Secure Boot), and the firmware and stored settings are encrypted on the device.|Planned.<br><br>Required for V1.0
Secure Web Interface (HTTPS)|Serve the web interface over HTTPS.  Until then it uses plain HTTP, so only use it on a network you trust.|Planned for a later release
Multiple Inverters|Support several inverters on one bus, each with its own Modbus server ID.|Planned for a later release
MQTT Autodiscovery|Autoconfigure Sensors in Home Assistant|Planned for V2.0
Backup Wi-Fi|If Wi-Fi #1 fails connect to Wi-Fi #2|Planned for V2.0
Modbus TCP Server|Allow clients to send commands to the server bus via Modbus TCP|Needs some research.  This would be a great feature to allow inverter configuration.

## Some Home Assistant Dashboards

![image](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/88bc1e2e-1869-4257-a952-f50e442fe143)

![image](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/40d064ba-f5d9-4137-9d57-fc75ebe5cbee)

![image](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/f13c9e1e-b10f-4937-84f1-ec0e4db0a6b9)

![image](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/999cf053-e936-4011-abbc-5887a81cffcd)

![image](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/44ea2ccc-f743-4f4e-be24-03ad1a887011)


The logger itself has a rich set of diagnostics data:

![image](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/3e173829-5933-4615-9041-bc07f55b4fda)

