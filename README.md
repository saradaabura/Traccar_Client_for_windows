# Traccar Client for Windows
**English/英語**  
日本語版README[README Japanese](./README_ja.md)  
  This app is a Traccar Client that runs on Windows. Just like the Traccar Clients for Android and iOS, it can retrieve location information and send it to the Traccar server. However, not all features are implemented.
It will not **send location information** to any server other than the one configured by the user. Information on nearby Wi-Fi access points (BSSID, RSSI) is sent to [BeaconDB](https://api.beacondb.net/v1/geolocate) for the purpose of **determining location**.
## Features
This application includes the following features:
- Sending location data and battery level to the Traccar server configured by the user
- Customization of device name and transmission interval
- Saving customizations (settings)
- Background transmission of location data
- Buffering of location data while offline
- SOS transmission feature (alarm query)
## Overview of Operation
　User settings are saved in `config.json`. The app loads `config.json` upon launch. It retrieves and transmits location data at the configured interval. The process of retrieving and transmitting location data (what happens when you tap “Send Now”) is explained below with text and illustrations.
![About this App (illustration)](./Traccar_Client/images/about_this_app.svg)
### 1. Retrieving Wi-Fi and Battery Information
　First, the app uses the `netsh` command to retrieve the BSSIDs (MAC addresses) and signal strengths (RSSI) of nearby Wi-Fi access points.
　Battery level and charging status are retrieved using the Win32 API.
### 2. Retrieving Location Information
  The app checks whether it can send data to the Traccar server configured by the user and determines whether it is online. If it is offline, it saves the Wi-Fi information and battery information obtained in (1), along with the location information and current time obtained in (2), to a local file (offline_buffer.json). Once it confirms that the app is online, it sends the Wi-Fi BSSID and RSSI obtained in (1) to the [BeaconDB API](https://api.beacondb.net/v1/geolocate) to retrieve location information (longitude and latitude) and accuracy.
### 3. Sending Location Data
  If the device is online, it sends the location data, accuracy, and remaining battery level to the Traccar server configured by the user. The protocol used is OsmAnd. The data is sent via an HTTP GET request with the query parameters (deviceid lat lon timestamp batt charg accuracy).
### 4. Sending the Offline Buffer
　This process is performed after verifying whether data can be sent to the Traccar server configured by the user. The app retrieves location information from BeaconDB and sends the data stored in `offline_buffer.json` to the Traccar server. Data that has been successfully sent is deleted from `offline_buffer.json`.