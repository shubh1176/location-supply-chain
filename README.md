# Location Supply Chain

A research project about where Android apps actually send your location.

Phones leak location constantly — not only to the app you are using, but to the advertising and
analytics SDKs bundled inside it, which forward it to servers that can sit anywhere in the
world. In 2026 this stopped being abstract: US Central Command reported adversaries buying
commercial location data to track personnel, and the US military began turning off advertising
IDs. The same apps, the same SDKs, and the same Advertising ID all work the same way in India,
but there isn't a clear public picture of where that data ends up.

This project has two parts.

**A measurement study.** It runs apps that are popular in India and watches their network
traffic to find the ones that send precise location together with a persistent device
identifier. For each one it traces the destination back to the SDK that collected the data, the
company that owns the SDK, and the country the server sits in. The result is a *location supply
chain* — a map from an app you installed to a company you've never heard of in a country you
didn't choose.

**A phone app, "OpSec Mode".** An Android app (no root) that uses those findings to block the
leaky destinations on-device, scores each installed app for location risk, and offers a one-tap
pass to tighten things up: reset the advertising ID, pull back background-location permissions,
and flag apps that are on the banned list.

The study produces the knowledge; the app enforces it.

## Architecture

```mermaid
flowchart LR
    subgraph STUDY["Measurement study"]
        A["Apps popular in India"] --> B["Rooted Android emulator<br/>(automated UI driving)"]
        B --> C["Traffic capture"]
        C --> D["Find precise location +<br/>persistent identifiers"]
        D --> E["Attribute each destination:<br/>SDK → company → country"]
        E --> F[("Location supply-chain map")]
    end
    subgraph APP["OpSec Mode (phone)"]
        F -. informs .-> G["On-device blocker<br/>(local VPN, no root)"]
        G --> H["Per-app risk score<br/>+ one-tap hardening"]
    end
```

## Status

The measurement side runs end-to-end and produces the supply-chain map. The Android app is
written and builds in Android Studio. The parts that need real Android hardware — live capture
on the emulator, and the on-device VPN actually filtering traffic — are tested on a device
rather than in this repo.

## A note on design

Everything the tool does is visible to the user and documented. There is no hidden data
collection and no hidden access path of any kind — the whole point of the project is to expose
that pattern in other apps, so the tool has to hold itself to the same standard.

## Layout

```
measurement/   The measurement study (Python)
  detectors/   Finding location + identifiers in captured traffic, and the analyzer
  capture/     Traffic-capture tooling
  frida/       Helper for inspecting apps that pin certificates
  attribution/ Destination → SDK → company → server country
  pipeline/    Orchestration: drive an app, capture, save
opsec-app/     The Android app: on-device blocker, risk scoring, hardening
  tools/       Turns the study's map into the app's blocklist
```

## Scope

Research on devices and accounts you control. The study observes what apps send; it does not
interfere with any server. "Server country" means the connection endpoint, which may be a CDN,
not a claim about where data ultimately rests.
