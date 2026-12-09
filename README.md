# Metrics

A helmet clip and the rider's phone detect a crash, then write a signed work-injury record an insurer can pay on. Built for Hong Kong delivery riders.

**[Live demo](https://metricsfile.vercel.app)** | [Architecture](docs/ARCHITECTURE.md) | [Detector results](ml/out/results.md) | [Briefing deck (PDF)](docs/briefing-deck.pdf) | [Judges guide](docs/JUDGES_GUIDE.md)

[![checks](https://img.shields.io/github/actions/workflow/status/KarinaKKarinaK/metrics/checks.yml?branch=main&label=checks&style=flat-square&logo=github)](https://github.com/KarinaKKarinaK/metrics/actions/workflows/checks.yml)
[![demo](https://img.shields.io/website?url=https%3A%2F%2Fmetricsfile.vercel.app&label=demo&up_message=live&style=flat-square)](https://metricsfile.vercel.app)
![tests](https://img.shields.io/badge/tests-33%20web%20%2B%20pipeline-6b4cff?style=flat-square)
[![license](https://img.shields.io/badge/license-MIT-3b82f6?style=flat-square)](LICENSE)

<p align="center">
  <img src="docs/assets/readme/crash-trace.gif" alt="A crash window: steady riding, a 25 g impact spike, then stillness" width="90%">
</p>

Hong Kong is about to make delivery platforms liable for rider injuries, but nobody records the crash. Metrics is that missing record. It is the sensor, the trigger and the data standard, not the insurer.

## What it does

- Detects a crash from a HK$110 helmet clip (ESP32 + MPU-6050) or the rider's own phone.
- Gives the rider 30 seconds to cancel, then sends location and a likely trauma profile to dispatch.
- Writes an Ed25519-signed, hash-chained event record that names every app with an open order at impact, so liability between platforms is a lookup.
- Lets an insurer pay a fixed tier one amount within a day, on top of statutory compensation.
- Gives the Labour Department aggregate-only views: injuries by time left on the delivery clock, mode, hour and heat.

## How it works

- The clip streams 100 Hz accelerometer and gyroscope data over Bluetooth to the phone, which sends 6 second windows to the API.
- The server extracts features (a TypeScript port of `ml/features.py`, checked by a parity test) and runs a gradient boosting model exported to JSON.
- If p(crash) >= 0.5 and the rider is on shift, a 30 second cancel window starts. Silence confirms the event.
- The confirmed record is signed and served to dispatcher, insurer, liable platforms and the rider. The schema is public at [`/api/schema`](https://metricsfile.vercel.app/api/schema) and checkable at [`/api/verify`](https://metricsfile.vercel.app/api/verify).
- Raw sensor data stays on the rider's device. No per-rider risk score exists anywhere in the system.

Diagrams, the record schema and every live page: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Results

Trained on UMAFall (625 trials, 19 people), scored with 5-fold leave-subjects-out cross-validation at threshold 0.5. 95% bootstrap intervals in [ml/out/results.md](ml/out/results.md).

| Metric | Value |
|---|---|
| Crash recall | 0.933 [0.898, 0.963] |
| Precision | 0.933 [0.898, 0.962] |
| AUROC | 0.992 |
| False alarms, real motorbike riding (TU Wien, 15.3 h) | 0.20 per hour [0.04, 0.57] |
| Falls caught in the live loop, held-out people | 200 of 208, median 2.1 s after impact |

UMAFall falls are simulated by volunteers, not road crashes. Limits, the self-audit and the twelve variants we tried: [docs/DETECTOR.md](docs/DETECTOR.md).

## Recognition

- Best STEMB Integration Award, Imperial Global Hackathon Hong Kong and Macau 2026
- Grand Finalist: one of 16 teams out of 200+

## Tech stack

- **Web and backend:** Next.js 16, React 19, Tailwind 4, MapLibre GL, three.js, Vercel route handlers, Upstash Redis, Node `crypto` Ed25519.
- **ML and hardware:** Python, scikit-learn HistGradientBoosting (PyTorch for the MLP and CNN baselines), TypeScript inference, ESP32, MPU-6050, Arduino, Web Bluetooth, Hong Kong Observatory weather feed.

## Run it locally

```bash
# web app
cd web
pnpm install
pnpm dev            # http://localhost:3000
pnpm test           # detector, feature parity and store tests
pnpm build

# detector
cd ../ml
pip install -r requirements.txt
python3 train.py    # writes ml/out, then copy the four JSON files to web/src/lib/ml
python3 test_pipeline.py

# README charts (from the repo root)
cd ..
python3 docs/assets/readme/make_charts.py
```

Without environment variables the app keeps state in memory and makes a signing key per process, which is fine locally. Production uses Upstash Redis and a fixed Ed25519 key. See [web/README.md](web/README.md).

## More

- [Architecture](docs/ARCHITECTURE.md): system diagrams, event lifecycle, record schema, live pages, repository layout
- [Crash detector](docs/DETECTOR.md): model comparison, self-audit, what this does not prove, experiments, field data
- [Hardware](docs/HARDWARE.md): helmet clip parts and costs, enclosure, Bluetooth protocol
- [Problem, market and business model](docs/BUSINESS.md): the legal gap, market figures, insurance model, risk register, privacy, evidence base
- [Roadmap and next steps](docs/NEXT_STEPS.md)
- [Hackathon submission](docs/HACKATHON.md): Imperial Global Hackathon Hong Kong and Macau 2026, judge material, team, key dates
- [ml/README.md](ml/README.md), [firmware/](firmware/), [validation/](validation/)

Team Metrics: Karina Kalicka-Molin, Simone Copetti, Hannes Ganske, Maalon Jochmann, Alysa de Haas.

## License

Code is released under the [MIT License](LICENSE). Datasets keep their original licences. UMAFall is not redistributed here.
