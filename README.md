# ✈️ FlyOver

> **Turn your desk into a personal, real-time sky spotter.**

Everybody has probably used **Flightradar24** to find out what plane just left that contrail above their head, where it came from, and where it’s going. As an aviation geek, I find myself opening the app multiple times a day—but hunting around on a cluttered global map every time gets old fast.

**FlyOver** puts **your location at the center**. By capturing unencrypted 1090 MHz radio signals broadcast directly by aircraft via a local USB SDR antenna, it tracks what is passing above you offline, locally, and with zero delay.



## Features

* **Tells you where to look:** Calculates real-time **Angle** (compass direction) and **Elevation** (how high to tilt your head) relative to your home coordinates so you can spot the plane out the window.
* **Smart Flight Enrichment:** Enriches raw ICAO `hex` IDs on-demand via the Flightradar24 API (only queried when a plane enters range to keep API usage minimal) to display:
  * Origin & Destination
  * Airline
  * Aircraft details (Model, Registration, Serial Number, Age)
* **Built from Scratch in Rust:** Zero third-party black-box decoders—ADS-B frames are parsed and decoded manually at the bit level.



## Architecture 

```text
┌─────────────────┐     ┌───────────────────────┐     ┌─────────────────────┐
│  1090 MHz       │     │  Rust ADS-B Decoder   │     │  Sky Math Engine    │
│  USB SDR Dongle │───▶│  + On-Demand FR24 API │───▶│  (Az / El / ETA)    │
└─────────────────┘     └───────────────────────┘     └──────────┬──────────┘
                                                                 │
                                                ┌────────────────┴────────────────┐
                                                ▼                                 ▼
                                     ┌─────────────────────┐           ┌─────────────────────┐
                                     │  1. Terminal CLI    │           │  2. E-Ink Display   │
                                     └─────────────────────┘           └─────────────────────┘