# Carbon Monoxide & Gas Detector System (Arduino Uno)

A low-cost (~$20), open-source IoT safety device designed to detect Carbon Monoxide (CO), LPG, smoke, and propane while monitoring ambient temperature and humidity in real time.

🔗 **[Run Live Simulation on Wokwi](https://wokwi.com/projects/461612485329219585)**  
📄 **[View Project Presentation](./CO_Detector_Presentation_2.pptx)**

---

### Demo Video
https://github.com/user-attachments/assets/b3937b04-c865-4a84-a132-a9dbb5506419


---

### How It Works
1. **Warm-Up Phase (30s):** MQ-2 sensor heats up for calibration; LCD counts down while the RGB LED glows blue.
2. **Continuous Sampling:** Samples analog gas levels (0–1023 ADC) and DHT22 temperature/humidity every 300 ms.
3. **Threshold Detection:** Triggers an alarm if gas exceeds **500 ADC** or temperature exceeds **35°C**.
4. **Multi-Modal Alert:** Sounds a 1 kHz buzzer, switches the RGB LED to red, lights the 8-LED bar graph, and displays `GAS ALM` / `TMP ALM` on the 16x2 I2C LCD.
5. **Manual Silence:** Edge-triggered pushbutton (HIGH to LOW) silences the buzzer and turns the LED orange while the hazard remains active, then auto-resets once levels clear.

---

### Hardware & Pinout

| Component | Arduino Uno Pin(s) | Function |
|---|---|---|
| **MQ-2 Gas Sensor** | `A0` | Analog gas concentration reading |
| **DHT22 Sensor** | `D2` | Temperature & humidity monitoring |
| **16x2 I2C LCD** | `SDA`, `SCL` | Real-time status & alarm display |
| **RGB LED** | `D9`, `D10`, `D11` | System state indicator (Blue / Red / Orange) |
| **Buzzer** | `D5` | 1 kHz audible alarm |
| **Silence Button** | `D4` | Edge-triggered manual alarm silence |
| **8x LED Bar Graph** | `A1–A3`, `D6–D8`, `D12`, `D13` | Visual gas level meter |

