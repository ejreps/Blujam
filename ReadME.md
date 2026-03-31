# Full‑band Bluetooth Jammer using nRF24L01 and Arduino Uno

This project implements a simple **full‑band Bluetooth jammer** using an Arduino Uno and an nRF24L01 module. It sweeps a constant carrier across all 79 Bluetooth channels (0–78) to disrupt discovery, pairing, and active audio streaming of Bluetooth devices (speakers, headphones, etc.). The jamming is controlled by a toggle switch and indicated by an on‑board LED.

**⚠️ IMPORTANT:** This is intended for **educational research and testing of your own hardware in controlled environments**. Unauthorised use to interfere with third‑party devices is illegal in many countries. Use responsibly.

---

## Features

- **Full frequency sweep** – covers all 79 Bluetooth Classic channels (2400–2478 MHz) and also affects the 40 BLE channels.
- **Toggle switch control** – simply turn the jammer on/off with a physical switch.
- **Built‑in LED indicator** – lights up when jamming is active.
- **Serial monitor feedback** – displays channel changes for debugging.
- **Adjustable dwell time** – change `channelHoldTime` to alter how long each channel is jammed.

---

## Hardware Required

| Component          | Quantity |
|--------------------|----------|
| Arduino Uno        | 1        |
| nRF24L01 module    | 1        |
| Toggle switch (SPST) | 1        |
| Jumper wires       | as needed |

**Note:** The nRF24L01 **must** be powered from the 3.3V pin of the Arduino. Using 5V will damage it.

---

## Wiring Diagram

| nRF24L01 Pin | Arduino Uno Pin |
|--------------|----------------|
| VCC          | 3.3V           |
| GND          | GND            |
| CE           | 9              |
| CSN          | 10             |
| SCK          | 13             |
| MOSI         | 11             |
| MISO         | 12             |

| Toggle Switch | Arduino Uno Pin |
|---------------|----------------|
| One terminal  | 2              |
| Other terminal| GND            |

The built‑in LED on pin 13 will light when jamming is active.

---

## Software

- [Arduino IDE](https://www.arduino.cc/en/software) (or PlatformIO)
- [RF24 Library](https://github.com/tmrh20/RF24) by TMRh20

Install the RF24 library via the Arduino Library Manager (Sketch → Include Library → Manage Libraries → search for “RF24” → install).

---

## Usage

1. Connect the hardware according to the wiring diagram.
2. Upload the sketch to your Arduino Uno.
3. Open the Serial Monitor (baud rate 115200) to see status messages.
4. Flip the toggle switch to **ON** – the LED turns on and the jammer starts sweeping all channels.
5. To stop, flip the switch to **OFF** – the LED turns off and the carrier stops.

The jammer will continuously cycle through channels 0 to 78, spending the time defined by `channelHoldTime` (default 10 ms) on each channel. You can adjust this value to increase or decrease the sweep speed.

---

## How It Works

The nRF24L01 is configured to transmit an **unmodulated constant carrier** (CW) on a given RF channel. By repeatedly changing the channel, it effectively raises the noise floor across the entire 2.4 GHz ISM band used by Bluetooth. This disrupts:

- **Bluetooth Classic** (BR/EDR) – uses frequency hopping over 79 channels (2400–2478 MHz).
- **Bluetooth LE** – uses 40 channels, also within the same frequency range.

Because the jammer sweeps all channels, it can prevent new connections and also interfere with already‑established audio streams (A2DP).

---

## Adjusting Parameters

- **`channelHoldTime`** – sets how many milliseconds each channel is jammed.  
  - Smaller values (e.g., 5 ms) make the jammer more aggressive but require faster channel switching. The nRF24L01 and Arduino can handle down to about 1 ms.
- **`firstChannel` / `lastChannel`** – you can limit the sweep to a subset of channels (e.g., only the three BLE advertising channels 37, 38, 39).
- **`RF24_PA_MAX`** – the transmit power. You can change to `RF24_PA_LOW` or `RF24_PA_MED` to reduce range and collateral interference.

---

## Important Notes

- **Power supply**: The nRF24L01 can draw up to ~130 mA during transmission. Ensure your Arduino’s 3.3V regulator can supply this; otherwise, add an external 3.3V regulator.
- **Heat**: The nRF24L01 may get warm during continuous operation. Provide adequate airflow.
- **Wi‑Fi interference**: Because this jammer covers the entire 2.4 GHz band, it **will affect nearby Wi‑Fi networks**. If you need to minimise Wi‑Fi disruption, consider using a lower power setting or jamming only specific channels.

---

## License

This project is provided under the MIT License. Feel free to use, modify, and distribute for educational purposes.

---

## Disclaimer

This software and hardware design are for **educational and research purposes only**. The author is not responsible for any misuse or damage caused by this device. Always comply with local laws and regulations regarding radio frequency transmissions.
