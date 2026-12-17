# UOT Transport – Driver App

The driver side of the **University of Tripoli** bus system. Drivers log in, see the trips assigned to them, follow the route on a map, and show a QR code that students scan to board.

It works together with the [UOT Transport student app](https://github.com/Tyler34Durden/Uot-Transport-Flutter) and the same Laravel REST API.

<!-- Add 2–3 screenshots here -->

## Features

- **Driver login** and profile, with password change
- **Trips:** active and upcoming trips, with full trip details
- **Map:** the trip route and stations on Google Maps
- **Boarding QR code:** generated for each trip so students can check in by scanning it
- **Push notifications** with Firebase Cloud Messaging

## Tech stack

- **Flutter** and **Dart**
- **State management:** Bloc / Cubit
- **Networking:** Dio, with the Laravel REST API
- **Maps:** `google_maps_flutter`
- **QR codes:** `qr_flutter`
- **Firebase Cloud Messaging**, Lottie animations, SVG icons

## Project structure

The Flutter project is in [`uot_transport_driver_flutter/`](uot_transport_driver_flutter):

```text
lib/
  core/            API client, network config, colours, shared widgets
  auth_feature/    Login, profile, password
  home_feature/    Active and inactive trips, trip details, map, QR code
```

## Run it

```bash
cd uot_transport_driver_flutter
flutter pub get
flutter run
```

You need Flutter 3.27 or newer (Dart SDK ^3.6). The API base URL is set in `lib/core/network_config.dart`.

## Team

Built by [wasnAbdulgader](https://github.com/wasnAbdulgader) and [Mohey Aldeen Aghiela](https://github.com/Tyler34Durden) for the University of Tripoli Digital Transformation team.
