# Pollution Station

A low-cost, solar-powered monitoring station for the river at the bottom of the garden.

## Purpose

The river runs downstream of a sewage pumping station and through heavily farmed land. This project aims to:

- **Detect pollution events** early: sewage spills, slurry or silage leaks, and fertiliser or soil runoff.
- **Monitor water level** to track floods and spot whether high flows line up with sewage overflows.
- **Build an evidence record** with timestamped data that can back up reports to the Environment Agency and be compared with water-company storm overflow (EDM) data.
- **Contribute to citizen science** by sharing data with local river trusts and monitoring groups.

## How it works

An ESP32 microcontroller reads sensors in the river every ~15 minutes and sends the data over Wi-Fi or LoRa to a dashboard (e.g. Home Assistant or Grafana), which raises alerts on sudden changes.

| Measurement | Why |
|---|---|
| Turbidity | Muddy runoff, sewage solids |
| Conductivity | Sewage and fertiliser raise dissolved salts |
| Dissolved oxygen | Sewage and slurry use up oxygen, which kills fish |
| Temperature | Needed to correct other readings; affects oxygen |
| pH | Slurry and silage spills |
| Water level | Floods; correlation with sewage overflows |

A typical sewage signature is a sudden **drop in dissolved oxygen together with a rise in conductivity and turbidity**, often after rain.

## Approach

1. Collect a few weeks of baseline data in normal conditions.
2. Alert on rapid deviations rather than absolute values.
3. Cross-check spills with water-company EDM data and levels with the nearest Environment Agency gauge.
4. When an event is spotted, take photos and a water sample, then report it to the Environment Agency incident hotline: **0800 80 70 60**.

## Hardware

See the parts list file in this repository. The core build costs about £280–£330.

## Maintenance

- Calibrate the pH, EC and DO probes monthly.
- Clean the probes every 2–4 weeks to prevent algae fouling.
