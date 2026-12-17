# River Pollution & Level Monitor – Parts List

Rough UK prices. Suppliers: The Pi Hut, Pimoroni, DFRobot, Amazon UK.

## Electronics
| Part | Suggested item | ~£ |
|---|---|---|
| Microcontroller | ESP32 dev board (e.g. FireBeetle 2 ESP32-E – low sleep current) | 10 |
| Long-range radio (if Wi-Fi won't reach) | 2× Heltec WiFi LoRa 32 V3 (river + house) | 40 |
| ADC | ADS1115 16-bit module | 8 |
| Probe isolator | DFRobot analog signal isolator | 15 |
| RTC (optional) | DS3231 | 5 |

## Sensors
| Part | Suggested item | ~£ |
|---|---|---|
| Turbidity | DFRobot SEN0189 | 12 |
| Conductivity (EC) | DFRobot Gravity EC meter K=1 (DFR0300) | 60 |
| pH | DFRobot Gravity pH V2 (SEN0161-V2), industrial probe preferred | 40–70 |
| Temperature | DS18B20 waterproof + 4.7kΩ resistor | 5 |
| Water level | JSN-SR04T (budget) or A02YYUW (more reliable) ultrasonic | 10–20 |
| Upgrade: Dissolved oxygen | DFRobot Gravity DO kit (SEN0237) | 170 |

## Power
| Part | Suggested item | ~£ |
|---|---|---|
| Solar panel | 10–20W, 6V or 12V | 20–30 |
| Battery | 2× 18650 LiPo or 12V 7Ah LiFePO4 | 15–35 |
| Charge controller | DFRobot Solar Power Manager 5V, or small PWM controller for 12V | 15 |
| Buck converter (if 12V) | 12V→5V module | 3 |

## Housing & mounting
| Part | ~£ |
|---|---|
| IP67 enclosure (~200×150×100mm) | 15 |
| Cable glands (PG7/PG9 pack) | 5 |
| 50mm PVC pipe, drilled, as probe guard | 10 |
| Fence post/galvanised stake, U-bolts, stainless jubilee clips | 20 |
| L-bracket/arm for level sensor over water | 10 |
| Breathable vent plug | 3 |
| Silica gel packs | 2 |

## Wiring & consumables
| Part | ~£ |
|---|---|
| Waterproof connectors (SP13) or heatshrink + solder | 10 |
| Outdoor multi-core cable, 5–10m | 10 |
| Stripboard/perfboard, jumpers, headers | 8 |
| Calibration solutions (pH 4/7, EC 1413µS/cm) | 15 |

## Totals
- Core build (no DO, Wi-Fi): ~£280–£330
- + LoRa: +£40
- + Dissolved oxygen: +£170

## Software (free)
- ESPHome or Arduino IDE
- Home Assistant, ThingSpeak or InfluxDB + Grafana for graphs and alerts
