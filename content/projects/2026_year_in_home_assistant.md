---
title: "A Year in Home Assistant: My Most Interesting Smart Home Automations"
date: 2026-12-10
draft: false
tags: ["home-assistant", "smart-home", "automation", "yaml", "iot"]
summary: "A roundup of the most useful, quirky, and over-engineered Home Assistant automations I built this year—from two-stage adaptive lighting and a VoIP color-dialer to automated dishwasher scheduling and 915MHz water meter tracking."
---

Over the past year, my Home Assistant setup evolved from basic "motion turns on light" rules into a modular, state-aware system. Along the way, I solved a lot of edge cases—like lights fighting manual overrides, radar sensors triggering through walls, and appliances that need a nudge to run during off-peak hours.

Here is a breakdown of the most interesting automations I built this year, shared in case they spark ideas for your own setup.

---

## 1. The Two-Stage Adaptive Lighting Watchdog
Standard motion lighting is easy until you add circadian lighting (Adaptive Lighting), multiple sensors per room, and guests who hit wall switches. 

To eliminate race conditions and script thread locks, I consolidated my hallway, stairs, and living room lighting into a single **Watchdog** automation backed by native Home Assistant `timer` helpers:

* **Two-Stage Dimming:** When a room goes vacant for 8 minutes, the lights don't just snap off. They drop to a 10% "standby" glow for an hour before shutting off completely.
* **Festive Standby Mode:** During the holidays, a helper dropdown lets that 10% standby window trigger a slow-moving, dim dynamic scene (like *Aurora*, *Winter*, or *Christmas* via Scene Presets) instead of plain white light. Walking back into the room immediately stops the scene and restores normal circadian lighting.
* **Context-Aware Guards:** If the living room TV or AirPlay is actively playing, the watchdog pauses the room timer and refuses to overwrite movie-dimming. When the house enters **Global Sleep Mode**, timeouts drop from 8 minutes to 1 minute and skip the standby stage entirely.

---

## 2. "Rainbow Dial": Controlling Lights with a Landline Phone
One of the more fun projects this year was hooking up a physical telephone to Home Assistant via a local VoIP/SIP integration (`ha-sip`).

* **Dial `01`–`99`:** A template maps the two-digit extension mathematically across the hue color wheel (from 240° blue down to 0° red), pauses Adaptive Lighting's manual control, and sets the main floor lights to that exact shade.
* **Dial `100`:** Releases manual control and smoothly transitions the lights back to their normal circadian curve.

---

## 3. "Selective Purple Rain" Weather Lighting
Instead of checking a weather app, the house gives a subtle ambient cue when it starts raining outside.

* **Selective Accents:** When the local weather integration shifts to rain, the automation snapshots the current light states, locks Adaptive Lighting, and turns **only the odd-numbered bulbs** in the hallway and living room purple—leaving the even bulbs alone so the room stays functional.
* **Intensity-Based Shades:** Light drizzle triggers a pale lavender, standard rain triggers regal purple, and heavy downpours shift to dark violet. It also checks Sleep Mode so a midnight rainstorm dims to 20% instead of blasting 100% brightness.
* **Clean Restoration:** Once the rain stops, it restores the pre-rain snapshot and hands control back to Adaptive Lighting.

---

## 4. Automated "10 PM Floor Countdown" Dishwasher
My dishwasher supports remote start and projects a countdown timer onto the kitchen floor, which is great—except I kept forgetting to actually set the delay after loading it.

* **Evening Auto-Arming:** Whenever the dishwasher door is closed for 1 minute between 5:00 PM and 9:45 PM (and the unit is connected, ready, and has Remote Start enabled), Home Assistant wakes the machine, selects the *Auto* cycle, enables *AutoAir/EcoDry*, and calculates the exact relative delay to **10:00 PM** (rounded to 30-minute increments) before arming it.
* **Late-Night Fallback:** If the door is closed after 9:45 PM, a 10:00 PM fallback trigger catches it and starts the cycle directly.

---

## 5. Local Utility & Resource Monitoring (Water & Electric)
Getting utility data into the Home Assistant Energy Dashboard without relying on flaky third-party cloud APIs took two very different approaches:

* **Passive 915MHz Water Meter Tracking:** Using an RTL-SDR dongle running `rtl_433` over MQTT, Home Assistant listens to the unencrypted 915MHz broadcasts from my municipal water meter. A template filters specifically for my meter's ID (preserving the last known state whenever neighbors' meters broadcast) to track total gallon consumption, real-time water flow, and continuous/intermittent leak flags.
* **Electric Utility Scraping:** For electricity, I used the native `scrape` integration with a regex parser to pull hourly interval kWh usage directly from my utility's web portal every hour—turning a basic web page into a clean `device_class: energy` sensor.

---

## 6. Layered Dawn Sunrise & Deep-Dimming Bedtime
Rather than a harsh alarm or a single-step fade, my bedroom lighting uses multi-stage transitions:

* **Layered Dawn (25 Minutes):** On weekday mornings, Adaptive Lighting is paused and the **bedside lamps** ignite at 1% astronomical twilight indigo. Over 25 minutes, they transition through coral and warm amber. Only during the final stages of "civil dawn" do the **overhead ceiling lights** softly fade in at 1% warm white, capping at 10% brightness before handing off to Adaptive Lighting.
* **Staged Bedtime:** Triggering bedtime drops the bedroom speaker volume to 5%, fades the ceiling lights out over 10 seconds while dropping the bedside lamps to candle-warm 1500K at brightness `1`, holds briefly, and then fades the bedside lamps to black over 15 seconds.

---

## 7. Self-Calibrating mmWave Radar Presence
mmWave radar sensors (like the Apollo MSR-2) are fantastic for detecting someone sitting still at a desk, but they are notorious for phantom triggers and hallway bleed-through.

* **Filtered Occupancy & Reload Safety:** I wrapped the raw radar sensors in template binary sensors with short `delay_on` and `delay_off` buffers, paired with a lux threshold so lights don't turn on in a bright room. The office automation also listens for Home Assistant restarts and YAML reloads so lights never get stranded on if the room empties during a reboot.
* **One-Click Auto-Calibration Script:** Instead of manually tweaking 9 different distance gates, I wrote a calibration script. You leave the room, trigger it, and it turns on engineering mode, samples empty-room move/still energy across all 9 gates for 45 seconds, adds a configurable safety headroom percentage, and writes the new thresholds directly back to the sensor.

---

## 8. Ambient Data & Safety Indicators
Smart lights are great for surfacing information without needing to look at a phone:

* **Ozone Generator Safety Net:** Running an ozone machine requires an empty room. Turning on its smart plug flashes nearby indicator lights bright magenta continuously. After 10 minutes, it fires a **critical iOS push notification** with a destructive *"Turn Off Machine"* action button. Once turned off, the lights glow solid green for 15 minutes as an all-clear.
* **On-Demand Air Quality (AQI):** Long-pressing a bedroom wall switch (or automatically on outdoor permanent lights) pulls live AirNow data and shifts the lights to the official EPA color scale (green through maroon).
* **Plant Hydration & Game-Day Alerts:** A soil moisture sensor turns a kitchen LED red when dry, blue when overwatered, and flashes green for 5 seconds when hydration returns to the healthy 30–80% zone. Outside, a template trigger watches a live sports sensor and fires a 30-second animated celebration on the permanent outdoor lights whenever my team scores.