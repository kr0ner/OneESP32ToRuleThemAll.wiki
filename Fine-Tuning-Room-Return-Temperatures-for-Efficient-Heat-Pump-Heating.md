# Fine Tuning Room Return Temperatures for Efficient Heat Pump Heating

## Overview
Optimizing the **return temperatures of individual heating circuits** improves the efficiency of a heat pump system.  
Lower and more uniform return temperatures enable the heat pump to operate with a higher **coefficient of performance (COP)**.  
Using **Dallas DS18B20 temperature sensors** attached to each return line allows precise monitoring and adjustment.

---

## Hardware Setup
The first image shows a **heating circuit distributor** equipped with DS18B20 temperature sensors.  
Each sensor is clamped to the individual return line using 3D printed holders.  

🔗 3D printable clamps: [https://www.printables.com/model/1117829-hose-clip-for-6mm-ds18b20-probe/files](https://www.printables.com/model/1117829-hose-clip-for-6mm-ds18b20-probe/files)

**Example setup photo:**  
<img width="1721" height="1287" alt="image" src="https://github.com/user-attachments/assets/230638f8-fe4b-4afb-935e-17cd57b6bad4" />

---

## ESPHome Configuration Example
Below is a minimal **ESPHome** configuration snippet for a DS18B20 sensor connected to `GPIO1`:

```yaml
one_wire:
  - platform: gpio
    id: bus_ug_eg
    pin: GPIO1

sensor:
  - platform: dallas_temp
    one_wire_id: bus_ug_eg
    address: 0x18000000b9f5e328
    name: "Gäste Badezimmer Rücklauf Temperatur"
    id: gaeste_badezimmer_ruecklauf_temperatur
    device_class: temperature
    unit_of_measurement: "°C"
    accuracy_decimals: 1
    icon: mdi:thermometer
    update_interval: 5min
```

---

## Data Visualization and Adjustment
The second image shows the **temperature profiles** of various rooms over time.  
After fine-tuning, most return temperatures are closely aligned, indicating balanced flow and heat distribution.  
Only the bedroom remains slightly cooler, while bathrooms are kept a bit warmer for comfort.

**Example temperature graph:**  
<img width="1039" height="331" alt="image" src="https://github.com/user-attachments/assets/c560d816-c964-4fe4-a0c6-a74d00cd7ad3" />

---

## Fine-Tuning Procedure

1. **Measure Baseline**  
   Record all return temperatures under stable heating operation.
2. **Identify Outliers**  
   Rooms with significantly higher return temperatures receive too much flow.
3. **Adjust Flow**  
   Reduce flow in those rooms using the **flow adjustment valves** on the manifold.
4. **Wait and Observe**  
   Allow several hours for the system to stabilize before making further changes.
5. **Repeat**  
   Continue until all rooms show similar return temperatures (±0.3 °C).

🎯 **Goal:** Achieve uniform return temperatures while maintaining comfort.  
Lowering the mean return temperature reduces compressor load and increases **overall heat pump efficiency**.

---

## References

- **Dallas DS18B20 sensors (eBay):** [https://www.ebay.de/itm/306304209357](https://www.ebay.de/itm/306304209357)  
- **3D printed probe clips:** [https://www.printables.com/model/1117829-hose-clip-for-6mm-ds18b20-probe/files](https://www.printables.com/model/1117829-hose-clip-for-6mm-ds18b20-probe/files)  
- **ESPHome documentation:** [https://esphome.io](https://esphome.io)

---

✅ *Balanced flow and uniform return temperatures directly translate to better heat pump performance and lower energy costs.*