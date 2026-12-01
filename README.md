# Announcement Ears

**A phone that listens to the station for you.**

Say your train number once, put the phone away, and get a spoken + vibrating alert in Tamil / Hindi / English the moment your platform changes or your train is delayed or cancelled.

Built for **Scaler × Wispr Flow – India Runs on Voice** (Everyday Access).

## Problem

Indian railway loudspeaker announcements are fast, often only Hindi/English, and repeated once or twice. Missing them means rushing with luggage or missing the train. ~2.3 crore passengers travel daily. Most affected: elderly, first-time travellers, language mismatch, hard-of-hearing, low-vision.

Existing options (boards, apps, asking staff) need free hands/eyes/data/language. None act as a **personal silent listener** that only wakes for *your* train.

## Solution

**Don’t translate the whole station. Listen for one number.**

1. Choose languages (“Talk to me in” / “Station announces in”)
2. Say or type the train number (voice confirmation)
3. Start Trip Mode → continuous listening, screen stays on
4. Other trains ignored
5. Your train + keyword (platform / delayed / cancelled) → spoken alert + vibration + large card
6. Confidence tiers: Confirmed / Maybe (“check the board”) / Ignore
7. Clear disclaimer: display board is the official source

## Run

```bash
docker compose up --build