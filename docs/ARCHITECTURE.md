# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Flutter interface]
    L1[State and routing]
    L2[Repositories]
    L3[Server logic]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Firebase]
    L3 --> X1[Maps]
    L3 --> X2[Device]
```

## 2. Main flow

```mermaid
flowchart LR
    R[Rider or parent] --> F[Find verified driver]
    F --> N[Negotiate within band]
    N --> B[Booking]
    D[Driver location] --> T[Live trip map]
    B --> T
    T --> S[SOS, chat, rating]
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Flutter interface | Role-based screens, English and Urdu |
| State and routing | Riverpod and go_router |
| Repositories | Live Firebase or seeded sample data |
| Server logic | Cloud Functions and security rules |


## 4. Connected systems

| System | Used for |
|---|---|
| Firebase | Authentication, Firestore and Realtime Database, Storage, Messaging, Functions |
| Maps | Google Maps and OpenStreetMap |
| Device | Location |
