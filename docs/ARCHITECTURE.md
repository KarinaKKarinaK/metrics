# Architecture

How Metrics turns a sensor window into a signed event record, what the record contains, and where the code lives.

<p align="center">
  <img src="assets/readme/crash-trace.gif" alt="A crash window: steady riding, a 25 g impact spike, then stillness" width="90%">
</p>

## System architecture

```mermaid
flowchart LR
  subgraph Rider["Rider device"]
    H["Helmet clip<br/>ESP32 + MPU-6050<br/>100 Hz IMU"]
    P["Phone<br/>accelerometer, GPS,<br/>shift state"]
    H -- "BLE notify<br/>5 frames / 80 bytes" --> P
  end

  subgraph Cloud["Metrics API on Vercel"]
    T["/api/telemetry<br/>6 s window"]
    F["Feature extraction<br/>port of ml/features.py"]
    D{"Gradient boosting<br/>p(crash) >= 0.5"}
    W["30 s cancel window"]
    R[("Event record<br/>Redis")]
    S["Ed25519 signer"]
    HZ[("Hazard cells<br/>50 m grid, no rider id")]
  end

  subgraph Readers["Who reads the record"]
    DS["Dispatcher<br/>location + triage"]
    UW["Insurer<br/>parametric payout"]
    PL["Platforms<br/>apportionment"]
    RD["Rider<br/>signed printable copy"]
  end

  HKO["Hong Kong Observatory<br/>heat band"] --> T
  P -- "HTTPS, raw window" --> T --> F --> D
  D -- "no" --> HZ
  D -- "yes" --> W
  W -- "rider taps OK" --> X["cancelled"]
  W -- "silence" --> R --> S
  S --> DS & UW & PL & RD
```

## One crash, end to end

```mermaid
sequenceDiagram
  autonumber
  participant Helmet as Helmet clip
  participant Phone as Rider phone
  participant API as Metrics API
  participant Disp as Dispatcher
  participant Ins as Insurer
  Helmet->>Phone: 100 Hz IMU over BLE
  Phone->>API: POST /api/telemetry (6 s window, position)
  API->>API: features, gradient boosting, p = 0.97
  API-->>Phone: event detected, 30 s countdown
  Note over Phone: Rider can tap "I'm OK"
  alt rider cancels
    Phone->>API: POST /api/events/:id/cancel
    API-->>Phone: cancelled, nothing leaves the device
  else 30 s of silence
    API->>API: sign impact facts (Ed25519)
    API->>Disp: location, peak g, tilt, stillness, triage profile
    API->>Ins: signed record, active platform and job
    Ins-->>Phone: tier one payout within 24 h
  end
```

## Event lifecycle

```mermaid
stateDiagram-v2
  direction LR
  [*] --> detected: p(crash) >= threshold, rider on shift
  detected --> cancelled: rider taps OK within 30 s
  detected --> confirmed: 30 s silence
  confirmed --> paid: insurer verifies signature, tier one paid
  cancelled --> [*]
  paid --> [*]
```

## The record is the standard

Every reader, from dispatcher to court, reads the same schema. It is served as JSON Schema at [`/api/schema`](https://metricsfile.vercel.app/api/schema) and verifiable at [`/api/verify`](https://metricsfile.vercel.app/api/verify). Source: [web/src/lib/schema.ts](../web/src/lib/schema.ts).

```mermaid
classDiagram
  direction LR
  class EventRecord {
    id
    riderId  random, on device
    platform  most recent app
    jobId
    activeJobs  every app with an open order
    apportionment  liability split
    sources  phone / helmet
    prevHash  hash of previous record
    ts
    deadlineSec  delivery clock at impact
    mode  motorcycle / bicycle / walking
    lat, lng
    peakG, tiltDeg, stillSec
    confidence
    status
    signature  Ed25519
  }
  class Settlement {
    status  paid / cancelled
    paidAt
    payoutHkd
    signature  Ed25519
  }
  class Triage {
    profile
    mechanism
  }
  class Insurance {
    premiumWindowHkd
    payoutHkd
    paidAt
  }
  class Context {
    rain
    heat  green / amber / red
    fatigue  0..1
  }
  EventRecord *-- Triage
  EventRecord *-- Insurance
  EventRecord *-- Context
  EventRecord *-- Settlement
```

Two fields matter most for the new law. `activeJobs` lists every app with an open order at impact and `apportionment` splits the liability between them, so multi-platform apportionment is a lookup. `deadlineSec`, the seconds left on the delivery clock at impact, is the first dataset that links time pressure to injury.

## Live pages

| Page | What you see |
|---|---|
| [`/`](https://metricsfile.vercel.app) | The pitch, live stats, hardware and the record |
| [`/demo`](https://metricsfile.vercel.app/demo) | Full pipeline on a 3D map of Hong Kong: rider, sensor trace, dispatcher, underwriter |
| [`/rider`](https://metricsfile.vercel.app/rider) | Open on your phone. It streams your real accelerometer to the detector. Drop it on a bed |
| [`/dispatch`](https://metricsfile.vercel.app/dispatch) | Dispatcher view only |
| [`/underwriter`](https://metricsfile.vercel.app/underwriter) | Insurer view only |
| [`/record`](https://metricsfile.vercel.app/record) | The event record, field by field |
| [`/labour`](https://metricsfile.vercel.app/labour) | Labour Department view: injuries by time left on the delivery clock, mode, hour, heat. Aggregates only |
| [`/poster`](https://metricsfile.vercel.app/poster) | Printable A0 poster with the STEMB map |

## Repository layout

```
.
├── web/                  Next.js 16 app on Vercel: landing, /demo, /rider, /dispatch,
│   │                     /underwriter, /record, /poster, API routes
│   ├── src/lib/          detector, feature port, record schema, signer, store, tests
│   └── scripts/          production validation script
├── ml/                   detector training: UMAFall loader, synthetic rider set, export
│   └── out/              results, model.json, out-of-fold predictions, parity data
├── firmware/             ESP32 helmet sketch and Bluetooth protocol
├── hardware/             enclosure drawing, exploded view, superseded concept
├── validation/           drop test protocol and runs
├── docs/
│   ├── research/         evidence table, market, insurance model, governance, judges, ordinances
│   ├── submission/       150-word proposal, video plan and script, captions, Q&A prep
│   ├── assets/           README graphics and the script that draws them, photos
│   ├── CONTEXT.md        hackathon rules, judging criteria, team, idea history
│   ├── IMPLEMENTATION_PLAN.md
│   └── briefing-deck.pdf
└── .github/workflows/    tests and build on every push
```
