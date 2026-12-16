# Technical Case Study: Vango

A Flutter app for booking verified vans and following trips live, with roles for riders, parents, drivers and administrators. It is based on read-only inspection of the project. No source is reproduced; descriptions are deliberately high level.

## 1. Context

Vango organises shared van transport. Riders and parents find verified drivers, agree a fare and follow the trip; drivers manage seats; administrators review documents and set fare limits. Settlement is by cash confirmation in the app.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Trust | Drivers are verified before they appear |
| Visibility | Families can follow a trip |
| Language | English and right-to-left Urdu |
| Sample-mode safety | Sample data is separate from live data |


## 3. Architecture

The main parts, from the interface down: Flutter interface; State and routing; Repositories; Server logic. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### Fair negotiation with limits

Open haggling lets either side drift far from a reasonable fare. So offers are constrained to a band the administrator controls. Some agreements outside the band are not possible.

### One app for four roles

Separate apps would triple the maintenance. So roles share one codebase with role-specific navigation and server-side rules. Every change has to be checked across roles.

### A sample mode that cannot touch live data

Showing the product should not create real bookings. So a seeded sample mode sits beside the live mode. Two data paths to maintain.

## 5. Technology

| Layer | Technology |
|---|---|
| App | Flutter / Dart, `flutter_riverpod`, `go_router` |
| Backend | Firebase Auth, Firestore, Realtime Database, Storage, Messaging, Cloud Functions |
| Maps | `google_maps_flutter`, `flutter_map`, `geolocator` |
| Testing | Flutter tests, security-rule tests and browser journey checks on emulators |
