# StopGdo

**StopGdo** is a map of small, independent local food producers and shops:
dairies, farms, agritourisms, butchers, growers, markets. It helps you buy
directly from the people who produce, instead of from large retail chains
(*GDO*, the Italian *grande distribuzione organizzata*).

## What it does

- **Map of local businesses** around you, on OpenStreetMap. Tap a marker to
  see sector, description, address and contacts.
- **Sectors**: dairy, agritourism, farm, butcher, distributor / retailer,
  livestock breeder, farmer, fish farming, market, poultry farmer, fruit &
  vegetables.
- **Contact the business** directly through Telegram, WhatsApp or its
  website, or **share** it with a friend.
- **Suggest a business** that is missing from the map: give its name and
  city, plus anything you know (address, website, contacts). Voice dictation
  is available. Suggestions are checked before they appear: chains and large
  retailers are not added.
- **Do you run a small business?** Create an account and put your own
  activity on the map, with description, location and contacts, and keep it
  up to date.
- **Messages**: registered users can chat with each other, for example to
  ask a producer about availability, with a notification for new messages.
- **Available in 6 languages**: English, Italian, German, Spanish, French
  and Russian, following the phone's language.

You can browse the map and suggest businesses without an account. An account
(email and password) is needed only to publish your own activity and to use
messages; you can delete it at any time from your profile.

## Requirements

- **Android 7.0 or newer**.
- An internet connection.

## Install

1. Download `stopgdo-<version>.apk` from the assets of this release.
2. Open it on the phone and allow installing from this source when Android
   asks ("Install unknown apps").
3. Optional, for automatic updates: add the app to
   [Obtainium](https://github.com/ImranR98/Obtainium) using
   `https://github.com/draglag/releases` as the source and `stopgdo` as the
   release filter, since the repository hosts more than one app.

If you already have an older version installed, the new APK installs over it
and keeps your login.

## Permissions

| Permission | Why |
|---|---|
| Location | Centre the map on where you are and find your activity's position. Optional: without it you can still move the map by hand. |
| Notifications | Tell you about new messages. Optional. |
| Microphone | Only for voice dictation when suggesting a business. Optional. |
| Internet | Load the map and the businesses. |

## Privacy

Browsing the map needs no account and no personal data. If you register, your
email is used only to log in and recover your password; what you publish
about your activity (name, description, position, contacts) is public on the
map. Messages are visible only to you and the person you are talking to.

## License

StopGdo is free software, released under the
[GNU General Public License v3.0 or later](LICENSE).


# ESP32 Notifier

**ESP32 Notifier** forwards your Android phone's notifications to a small
display built with an ESP32 and a 1.8" TFT screen, over Bluetooth Low Energy.
Keep the phone in your pocket (or on the bike / car mount) and read messages,
calls and navigation directions on the little screen.

## What it does

- **Forwards notifications** from the apps you choose (WhatsApp, Telegram,
  SMS, email, anything) to the ESP32 display: app name, title and message.
- **Per-app filter**: only the apps you enable are forwarded; everything
  else stays on the phone.
- **Navigation mode**: notifications from Google Maps, Waze, TomTom, Sygic,
  HERE and OsmAnd are condensed to the turn instruction and the distance
  (e.g. *Turn right – 200 m*), easy to read at a glance.
- **Clock**: when no notification is showing, the display shows date and
  time, synced from the phone on connect and every 5 minutes (the ESP32 needs
  no Wi-Fi or RTC).
- **Configurable display time** for each notification, plus a **test
  notification** button in Settings.
- **Runs in the background** with a foreground service, and **reconnects
  automatically** to the last ESP32 if the link drops.
- **Log** of the last 100 forwarded notifications.

## Requirements

- **Android 7.0 or newer** with Bluetooth Low Energy. iOS is not supported:
  iOS does not let third-party apps read notifications.
- The **ESP32 display** described below, flashed with the ESP32 Notifier
  firmware.

## Install the app

1. Download `notifier_esp32-<version>.apk` from the assets of this release.
2. Open it on the phone and allow installing from this source when Android
   asks ("Install unknown apps").
3. Optional, for automatic updates: add the app to
   [Obtainium](https://github.com/ImranR98/Obtainium) using
   `https://github.com/draglag/releases` as the source and
   `notifier_esp32` as the release filter, since the repository hosts more
   than one app.

## First launch

The app asks for these permissions. All are needed for it to work:

| Permission | Why |
|---|---|
| Notification access | Read the notifications to forward. Android opens its settings page: enable *ESP32 Notifier*. |
| Nearby devices / Bluetooth | Scan for and connect to the ESP32. |
| Location | Required by Android 11 and older to scan for BLE devices. The app does not use your position. |
| Notifications | Show the persistent "connected" notification of the background service. |
| Ignore battery optimisation | Keep the connection alive when the screen is off. Recommended. |

Then:

1. **Bluetooth** tab: scan and tap **ESP32-Notifier** to connect. The app
   remembers it and reconnects automatically next time.
2. **Apps** tab: enable the apps whose notifications you want on the display.
3. **Settings**: choose how long each notification stays on screen and send a
   test notification to check that everything works.

## Build the display

### Parts

- ESP32 development board (ESP32-WROOM-32 / "ESP32 DevKit")
- 1.8" TFT SPI display, ST7735 controller, 160×128 (the common red board)
- 8 jumper wires, USB cable

### Wiring

![ESP32 to 1.8" ST7735 TFT wiring](docs/wiring.png)

| TFT pin | ESP32 pin | Notes |
|---|---|---|
| VCC | 3V3 | Use 3.3 V, not 5 V |
| GND | GND | |
| CS | GPIO 5 | Chip select |
| RESET | GPIO 4 | Also labelled RST |
| A0 | GPIO 2 | Data/command; also labelled DC or RS |
| SDA | GPIO 23 | SPI MOSI; also labelled DIN |
| SCK | GPIO 18 | SPI clock |
| LED | 3V3 | Backlight, always on |

Pin names vary slightly between vendors; the table lists the usual
alternatives.

### Flash the firmware

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and add the
   **esp32** board package by Espressif (Boards Manager).
2. Install from the Library Manager: **Adafruit ST7735 and ST7789 Library**
   and **Adafruit GFX Library**. BLE support is included in the esp32 board
   package.
3. Open the `esp32_notifier.ino` sketch from the project sources.
4. Board settings: **ESP32 Dev Module**, upload speed **921600**, partition
   scheme **Default 4MB with spiffs**.
5. Select the serial port and click **Upload**.

At power-on the display shows that it is waiting for the phone; once the app
connects it switches to the clock and starts showing your notifications.

## Troubleshooting

- **The ESP32 does not show up in the scan**: check that Bluetooth and the
  Nearby devices (or Location) permission are enabled, and that the ESP32 is
  powered and not connected to another phone.
- **Connection fails or drops repeatedly**: the app retries on its own,
  clearing Android's Bluetooth cache if needed. If it still fails, turn
  Bluetooth off and on, then reconnect from the Bluetooth tab.
- **Notifications stop when the screen is off**: allow the app to ignore
  battery optimisation, and on some phones (Xiaomi, Huawei, Samsung…) also
  allow background activity / autostart.
- **White or blank display**: check the wiring, especially CS, A0/DC and
  RESET, and that VCC and LED are on 3V3.
- **Nothing arrives from an app**: make sure the app is enabled in the
  **Apps** tab and that notification access is still granted in Android
  settings.

## Privacy

Notifications travel only from your phone to your ESP32 over Bluetooth. The
app has no account, no server and sends nothing to the internet.
