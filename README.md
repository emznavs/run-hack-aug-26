# Running Commentator

A live AI commentator for your runs. It watches your run as it happens — pace, heart rate, cadence, route, weather, personal history — and speaks into your headphones like a real sports broadcaster calling your race.

Hackathon project — August 2026.

Companion repo: [davidscode404/sonic-runner](https://github.com/davidscode404/sonic-runner).

---

## The idea

Running alone is quiet. Race day is not. The difference between a training run and a race is not the distance, it is the *atmosphere*: someone narrating the effort, calling out the splits, reminding you that the hill is nearly over and that you are 12 seconds ahead of the pace you needed.

Running Commentator manufactures that atmosphere for every run. It turns the live sensor stream from a phone or watch into a running narrative:

> "Two kilometres in, and she's settled into 5:12 — that is four seconds a kilometre faster than her last Tuesday tempo. Bridge climb coming up in 300 metres. This is where she faded last time. Let's see what she's got."

## What it does

- **Live audio commentary** — generated on the fly and streamed to headphones while you run, not a canned voice pack.
- **Reacts to what actually happens** — pace surges and drops, heart-rate drift, cadence collapse, the climb you are about to hit, the stop at a traffic light.
- **Knows your history** — compares today against your recent runs, your personal bests, and this exact route's previous attempts.
- **Course awareness** — uses elevation and route data to preview what is coming, not just describe what already happened.
- **Selectable commentator personas** — pick the voice and temperament calling your run.
- **Post-run highlight reel** — a short recap of the run's key moments, shareable as audio or text.

## Commentator personas

| Persona | Style |
| --- | --- |
| **The Classic** | Measured BBC athletics tone. Splits, tactics, respect for the distance. |
| **The Hype Man** | Loud, relentless, celebrates every kilometre like a finish-line sprint. |
| **The Analyst** | Data-first. Negative splits, decoupling, heart-rate zones, projected finish times. |
| **The Rival** | Slightly antagonistic. Reminds you your ghost from three weeks ago is still ahead. |
| **The Coach** | Calm and corrective. Cadence cues, breathing, effort management. |

## How it works

```
Watch / phone sensors ──► Ingest ──► Run State ──► Event Detector ──► Commentary
  GPS, pace, HR,          (stream)   (rolling      (what is worth      Engine (LLM)
  cadence, elevation                  window +      talking about?)         │
                                      history)                              ▼
                                          ▲                             TTS voice
  Strava / history ───────────────────────┘                                 │
  Route + elevation + weather ────────────┘                                 ▼
                                                                     Headphones
```

1. **Ingest** — the mobile app streams sensor samples (GPS, pace, heart rate, cadence, altitude) every second over a websocket.
2. **Run state** — the backend maintains a rolling picture of the run: current and average pace, splits, HR zones, distance covered, distance remaining, gradient ahead.
3. **Event detection** — a lightweight rules layer decides when something is *worth saying*: a kilometre split, a pace surge or fade, a climb starting, a personal best on track, a heart-rate spike, a long silence. This keeps the commentary sparse and relevant instead of constant chatter.
4. **Commentary engine** — detected events plus run state plus the athlete's history are turned into one or two sentences of broadcast-style speech by an LLM, conditioned on the selected persona and on what has already been said (so it never repeats itself).
5. **Voice** — streaming text-to-speech delivers the line to the runner's headphones within a couple of seconds of the moment it describes.
6. **Recap** — at the end, the stored event timeline is summarised into a highlight reel.

### Why an event layer instead of "ask the LLM every 10 seconds"

Constant narration is exhausting and expensive. The event detector is the product: it decides the *rhythm* of the broadcast. The model only speaks when something happened, which keeps latency, cost, and annoyance all low.

## Architecture

- **Mobile app** — records the run, streams sensor data, plays the returned audio, handles persona selection. Works with the phone's own GPS or a paired watch.
- **Backend** — websocket ingest, run-state service, event detector, commentary engine, TTS streaming, run storage.
- **Data sources** — live sensors, athlete history (previous runs and PBs), route elevation profile, weather.
- **Storage** — run timeline and generated commentary persisted for recaps and for future runs' comparisons.

## Tech stack (proposed)

| Layer | Choice |
| --- | --- |
| Mobile | React Native / Expo |
| Backend | Python (FastAPI), websockets |
| Commentary | Streaming LLM API |
| Voice | Low-latency streaming TTS |
| Storage | Postgres (runs, events, commentary) |
| History | Strava API import |
| Route data | Elevation + weather APIs |

Nothing here is fixed — the hackathon build should pick whatever gets a runner talking to fastest.

## Hackathon scope

**Must have (demo-critical)**

- Live sensor stream from a phone into the backend.
- Split, pace-change and climb events detected in real time.
- LLM commentary in at least two personas, spoken aloud with low latency.
- One end-to-end run demonstrated outdoors.

**Should have**

- Comparison against a previous run on the same route.
- Post-run highlight reel.

**Nice to have**

- Ghost-runner rivalry mode against a past attempt.
- Crowd noise and stadium ambience mixed under the voice.
- Live "listeners" — friends following your run and sending messages the commentator reads out.

**Explicitly out of scope**

- Training plans and coaching prescriptions.
- Social feed, followers, leaderboards.
- Native watch app (phone-paired is enough for the demo).

## Demo plan

1. Start a run in the app on a known local loop, persona set to *The Classic*.
2. Let the first kilometre split trigger commentary; the commentator compares it to the previous attempt on this loop.
3. Deliberately surge, then fade, on the climb — show the commentator reacting to both within seconds.
4. Switch persona mid-run to *The Hype Man* to show the tone change on the same data.
5. Finish, and play the generated highlight reel.

Fallback: a recorded sensor trace can be replayed through the same pipeline if the outdoor demo cannot run live.

## Risks and open questions

- **Latency** — the whole loop (event → text → speech) must land under ~2 seconds or the commentary feels detached from the moment. Streaming TTS and short lines are the mitigation.
- **Talking too much** — the tuning of the event detector's thresholds and cooldowns will make or break how it feels.
- **Repetition** — the model must be given what it has already said, or it will call the same split three ways.
- **Sensor noise** — GPS pace is jittery; smoothing is needed before anything is announced as a fact.
- **Battery and data** — continuous streaming on a long run is expensive; batching and on-device buffering may be needed.
- **Open**: how much personality is too much before it becomes irritating over a 60-minute run?

## Getting started

Nothing is built yet — this repository currently holds the concept. Setup instructions will land with the first backend and app commits.

## Team

Hackathon team, August 2026.
