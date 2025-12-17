# IEM Systems — Bill of Materials by Tier

_(Big-ticket / critical components only)_

---

## Tier 0 — Personal IEM (You own the wireless)

**Use when:** FOH provides you a mix; you just want reliable RF + pack quality.

- **Wireless IEM System (TX + 1 RX)**
  - _Purpose:_ Your RF hop + pack limiter
  - _Example:_ Shure **PSM300** (P3T + P3RA) or Sennheiser **EW IEM G4**
- **Directional Paddle Antenna (optional, high impact)**
  - _Purpose:_ RF stability, fewer dropouts
  - _Example:_ Shure **PA805**

---

## Tier 1 — Band IEMs (FOH provides mixes)

**Use when:** Band uses IEMs; FOH still builds mixes.  
Assume **N musicians**, **M stereo mixes**.

- **IEM Transmitters** _(qty = M)_
  - _Purpose:_ One transmitter per stereo mix
  - _Example:_ Shure **PSM300** transmitters (P3T)
- **IEM Bodypack Receivers** _(qty = N)_
  - _Purpose:_ One pack per musician
  - _Example:_ Shure **P3RA**
- **Directional Paddle Antenna (optional)**
  - _Purpose:_ Better RF even with 1–2 TX
  - _Example:_ Shure **PA805**

---

## Tier 2 — Band RF Rack (recommended for 3–8 TX)

**Use when:** Multiple mixes, tougher RF environments.

- **IEM Transmitters** _(qty = M)_
  - _Purpose:_ Stereo mix transmission
  - _Example:_ Shure **PSM300 / PSM900 / PSM1000**
- **IEM Bodypack Receivers** _(qty = N)_
  - _Purpose:_ Personal monitoring
  - _Example:_ **P3RA / P9RA+ / P10R+**
- **Antenna Combiner** _(qty = ceil(M / channels))_
  - _Purpose:_ Single shared TX antenna; reduced intermod
  - _Example:_ Shure **PA411** (4ch) or **PA821B** (8ch)
- **Directional Paddle Antenna**
  - _Purpose:_ Focused RF coverage toward band
  - _Example:_ Shure **PA805**
- **Power Conditioning / Distribution**
  - _Purpose:_ Clean power, single power-up
  - _Example:_ **Furman M-8x2**
- **Rack Case**
  - _Purpose:_ Portable, fast deploy
  - _Example:_ **SKB / Gator** 8U–12U

---

## Tier 3 — Full “Monitor World” (consistent anywhere)

**Use when:** You want identical mixes every night, independent of venue/FOH.  
Assume **I inputs**, **N musicians**, **M stereo mixes**.

- **Transformer-Isolated Mic Splitter** _(channels ≥ I)_
  - _Purpose:_ Independent FOH + monitor feeds
  - _Example:_ **Radial OX8** (+ expansion)
- **Monitor Mixer (Rack Digital)**
  - _Purpose:_ Build all mixes; EQ, dynamics, limiters, talkback
  - _Example:_ **Behringer X32 Rack** (alt: **Allen & Heath SQ-Rack**)
- **IEM Transmitters** _(qty = M)_
  - _Purpose:_ Stereo mix transmission
  - _Example:_ Shure **PSM300 / 900 / 1000**
- **IEM Bodypack Receivers** _(qty = N)_
  - _Purpose:_ Personal monitoring
  - _Example:_ **P3RA / P9RA+ / P10R+**
- **Antenna Combiner** _(qty = ceil(M / channels))_
  - _Purpose:_ RF density management
  - _Example:_ **PA411 / PA821B**
- **Directional Paddle Antenna**
  - _Purpose:_ Strong, stable RF field
  - _Example:_ **PA805**
- **Ambient / Crowd Mics** _(1–2)_
  - _Purpose:_ Restore room feel in ears
  - _Example:_ **RØDE NT5** pair or **Shure SM81**
- **Talkback Mic**
  - _Purpose:_ Band-only communication
  - _Example:_ **Shure SM58**
- **Playback / Click Interface**
  - _Purpose:_ Reliable tracks/click into mixer
  - _Example:_ **iConnectivity PlayAUDIO12**
- **Power Conditioning + Rack**
  - _Purpose:_ Reliability and fast setup
  - _Example:_ **Furman** + **10U–16U rack**

---

## Quick Sizing Defaults

- 5-piece band: start **M = 3** stereo mixes; grow as needed.
- If **M ≥ 3**, skip straight to **Tier 2** RF rack.
- If consistency is the pain point, **Tier 3** is the real fix.
