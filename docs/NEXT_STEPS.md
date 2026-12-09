# Roadmap and next steps

## Roadmap

From our dataset search and from fields that solved similar problems first. Details and sources: [docs/research/ROADMAP.md](research/ROADMAP.md).

| Next step | Borrowed from | Why | Status |
|---|---|---|---|
| Helmet and phone must agree within a second | Earthquake early warning networks | A dropped bag moves the phone, not the head | Built |
| Each record carries the hash of the one before | Certificate Transparency | Nobody, including us, can backdate or delete a record unseen | Built |
| Freeze 5 s before and after impact, 200 g sensor | Car event data recorders, concussion mouthguards | Full crash context, no clipping at 16 g, clip sleeps until a hit | Next |
| Cancel taps and hospital records become labels | Weak supervision | Real road crashes replace simulated falls over time | Collecting labels; retraining next |
| Hazard cells divided by rider traffic | Disease mapping | Busy roads stop looking dangerous just for being busy | Built |
| Add head-worn and two-wheeler data | Erciyes head sensor, Boubezoul motorcycle falls, CYCLEGYRO helmet gyro | Moves the model from trouser pocket to helmet and road | Next |

## Next steps

What is not done yet, and what is already built so each step plugs straight in.

| Next step | Why it matters | Already in place |
|---|---|---|
| Real rider data: team and pilot riders turn on research mode | Public rides already give 0.2 false alarms per real motorbike hour; our own riders, phone in pocket or helmet, are the test that counts | Research mode on `/rider`, `ml/pull_field_data.py`, field path in `ml/stream_eval.py`, counts on `/labour` |
| Retrain on real labels | The cancel taps and "what was it" labels become training data | Labels stored on every event, aggregated on `/labour` |
| Flash the helmet clip and run the drop tests | Measured helmet impacts and a detection rate with an interval | Firmware, Bluetooth client, `validation/DROP_TEST_PROTOCOL.md`, `train.py --extra` loader |
| 200 g sensor for the clip | No clipping at 16 g on hard head impacts | Triage bands already read peak g |
| Rider interviews | The human story, consent design checked by riders | Interview plan in `docs/submission/RIDER_INTERVIEWS.md` |
| One insurer, union or clinician on record | An outside voice on the trigger and the triage note | Insurer and Labour Department views live |
| An insurer partner and a sandbox application | Turns the modelled economics into a priced product | Sourced financial model with ranges (`docs/research/INSURANCE_MODEL.md`); tier one and two, apportionment and basis risk on `/underwriter` |
| Native speaker check of Nepali and Urdu | Consent a rider can actually read | All rider screens translated and marked pending review |
| Retention limit and an access log per reading party | Two privacy principles that are planned, not built | Rider keys, pseudonymous research data, aggregate-only labour view |
| The clip signs its own data | Proves a device measured the crash, not only that our server wrote it | Ed25519 signing, hash chain and signed settlements on the server |
