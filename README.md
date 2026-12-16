<div align="center">

# Vango: van transport booking app

**A Flutter app for booking verified vans and following trips live, with roles for riders, parents, drivers and administrators.**

### [Live web app: vango-7a661.web.app/app](https://vango-7a661.web.app/app/)

**Android · Web**<br/>
Flutter · Dart · Riverpod · Firebase · Google Maps

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

<table>
  <tr>
    <td><img src="assets/screenshots/vango-fare.webp" width="250" alt="Fare negotiation screen" /></td>
    <td><img src="assets/screenshots/vango-pickup.webp" width="250" alt="Pickup point choice screen" /></td>
  </tr>
</table>
<sub>Screens from the app's sample data.</sub>

</div>

---

## Project at a Glance

|  |  |
|---|---|
| **Project** | Transport booking and live tracking app |
| **Platforms** | Android and web |
| **Roles** | Riders, parents, drivers and administrators |
| **Booking** | Find a driver, book a seat and agree a fare within a range set by the administrator |
| **Safety** | Driver verification, live map, SOS, ratings and complaints |
| **Languages** | English and Urdu, with right-to-left layout; light and dark themes |
| **Modes** | A live Firebase mode and a seeded sample mode |


## Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/vango-fare.webp" width="220" alt="Fare negotiation screen"/><br/><sub><b>Fare</b><br/>Within a set range</sub></td>
    <td align="center"><img src="assets/screenshots/vango-pickup.webp" width="220" alt="Pickup point choice screen"/><br/><sub><b>Pickup</b><br/>Choose a point</sub></td>
  </tr>
</table>

## Key Features

- **Driver verification.** Documents are uploaded and reviewed by an administrator.
- **Family links.** Parents invite their children and follow their trips.
- **Negotiation.** Offers and counter-offers inside an allowed band.
- **Live tracking.** Trips are followed on a map.
- **Support.** SOS, chat, ratings and complaints.

## Engineering Highlights

### Fair negotiation with limits
- **Problem:** open haggling lets either side drift far from a reasonable fare.
- **Approach:** offers are constrained to a band the administrator controls.
- **Outcome:** both sides negotiate within known limits.

### One app for four roles
- **Problem:** separate apps would triple the maintenance.
- **Approach:** roles share one codebase with role-specific navigation and server-side rules.
- **Outcome:** behaviour stays consistent between them.

### A sample mode that cannot touch live data
- **Problem:** showing the product should not create real bookings.
- **Approach:** a seeded sample mode sits beside the live mode.
- **Outcome:** the product can be explored safely.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Vango system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    R[Rider or parent] --> F[Find verified driver]
    F --> N[Negotiate within band]
    N --> B[Booking]
    D[Driver location] --> T[Live trip map]
    B --> T
    T --> S[SOS, chat, rating]
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter / Dart, `flutter_riverpod`, `go_router` |
| Backend | Firebase Auth, Firestore, Realtime Database, Storage, Messaging, Cloud Functions |
| Maps | `google_maps_flutter`, `flutter_map`, `geolocator` |
| Testing | Flutter tests, security-rule tests and browser journey checks on emulators |


## Documentation

| Read | For |
|---|---|
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Features and flows |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |


## Source Code

This repository is a portfolio showcase of project work. It contains no source code; the project's code is private to its owners. See [RIGHTS.md](RIGHTS.md) for usage terms.
