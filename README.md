# Smart Home App

A Flutter interface for a smart home: device cards, a control screen for each device, and temperature data with warnings. Samet Soysal and I built it together to practise mobile interface design, animations and local storage.

<img src="docs/devices.png" width="320" alt="Device cards for air conditioner, speaker, lamp and router, with this month's electricity usage">

*Parts of the interface are in Turkish.*

## What it does

- **Home screen:** cards for the air conditioner, speaker, desk lamp and router, each with its current value and a switch
- **Device details:** a circular slider and mode selection for a device
- **Temperature screen:** a new reading every 5 seconds, with a blue warning below 16 °C and a red one above 24 °C
- **Local storage:** the starting values are read from `assets/data.json` and kept in an SQLite database on the phone

## What is simulated

The app is not connected to real devices. The temperature readings are random values between 15 and 25 °C, the electricity figures are fixed text, and the other values come from the sample data file.

## Run it

You need the Flutter SDK and an Android or iOS device or emulator.

```bash
git clone https://github.com/syrtm/smart-home-app.git
cd smart-home-app
flutter pub get
flutter run
```

## Stack

Flutter, Dart, sqflite (SQLite), go_router.

---

Built by [Selay Yırtımcı](https://syrtm.github.io) and Samet Soysal
