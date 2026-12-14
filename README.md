<div align="center">

<img src="docs/images/banner.svg" alt="Smart Car Parking System" width="100%">

<br>

![Board](https://img.shields.io/badge/board-Arduino%20Uno-00979D?logo=arduino&logoColor=white)
![Language](https://img.shields.io/badge/language-C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Libraries](https://img.shields.io/badge/external%20libraries-none-success)
![Simulator](https://img.shields.io/badge/simulator-Wokwi-8A2BE2)

**A three-space car park that opens its own gates, counts its own cars<br>and tells drivers when it is full.**

[**▶ Run it in your browser**](https://wokwi.com/projects/398968235634119681) · [How it works](#-how-it-works) · [Wiring](#-wiring) · [Code](Code)

</div>

---

## ✨ Highlights

| | Feature | What happens |
|:-:|---|---|
| 🚗 | **Automatic entry and exit** | A car closer than 60 cm raises the gate, which stays up until the car has passed |
| 🔢 | **Live space counter** | The LCD updates after every entry and exit |
| ⛔ | **Full-lot protection** | At zero spaces the entry gate stays shut and the LCD reads `Parking Full !` |
| ⚙️ | **Low-level by design** | LCD, servos and pins are driven by hand through `DDRx` / `PORTx` registers, with no `LiquidCrystal` or `Servo` library |

## 🔌 The circuit

<div align="center">
<img src="docs/images/circuit.png" alt="Wokwi circuit: Arduino Uno, LCD1602, two HC-SR04 sensors, two servos and a photoresistor" width="760">
</div>

| Qty | Component | Role |
|:-:|---|---|
| 1 | Arduino Uno | Controller |
| 2 | HC-SR04 ultrasonic sensor | Detects cars at the entrance and exit |
| 2 | Servo motor | Raises and lowers the gates |
| 1 | LCD1602 (16×2) | Shows messages and free spaces |
| 1 | Photoresistor module | Measures ambient light ([see roadmap](#-limitations-and-roadmap)) |

> [!NOTE]
> The code calls the distance sensors `IR_SENSOR_*`, but the circuit uses **HC-SR04 ultrasonic** sensors.

## 🧷 Wiring

| Component | Signal | Arduino pin |
|---|---|:-:|
| **Entrance sensor** | TRIG / ECHO | `A4` / `A5` |
| **Exit sensor** | TRIG / ECHO | `7` / `9` |
| **Entrance servo** | PWM | `A2` |
| **Exit servo** | PWM | `10` |
| **Photoresistor** | AO / DO | `A0` / `GND` |
| **LCD** | RS / E | `12` / `11` |
| **LCD** | D4 / D5 / D6 / D7 | `5` / `4` / `3` / `2` |
| **LCD** | VDD, A (backlight) | `5V` |
| **LCD** | VSS, RW, K | `GND` |

All sensors and servos also need `5V` and `GND`. On real hardware, add a 10 kΩ potentiometer on the LCD's `V0` pin to set the contrast.

## 🧠 How it works

```mermaid
flowchart LR
    A[/Entrance<br>HC-SR04/] --> U((Arduino<br>Uno))
    B[/Exit<br>HC-SR04/] --> U
    U --> C[Entrance servo]
    U --> D[Exit servo]
    U --> E[LCD 16×2]
```

On startup both gates close, the LCD greets with `Welcome` and the author's name, then shows `Spaces: 3`. From there the loop is a simple cycle:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Waiting
    Waiting --> Entering: car at entrance<br>and spaces > 0
    Entering --> Waiting: car gone, gate closes<br>spaces − 1
    Waiting --> Leaving: car at exit<br>and spaces < 3
    Leaving --> Waiting: car gone, gate closes<br>spaces + 1
```

### Inside the code

| Layer | Functions | Job |
|---|---|---|
| Logic | `loop`, `carEnteringDetected`, `carLeavingDetected` | Decide when to open a gate |
| Gates | `openGate`, `closeGate` | Sweep the servo 0° ↔ 90° with hand-timed pulses |
| Sensing | `measureDistance` | 10 µs trigger pulse, then `distance = duration / 29 / 2` (cm) |
| Display | `updateLCD`, `writeLCDCommand`, `writeLCDNibble` | HD44780 protocol in 4-bit mode |
| Hardware | `outputMode`, `turnHigh`, `returnValue` | Direct register access, replacing `pinMode` and friends |
| Timing | `delay_ms`, `delayMicro` | Busy-wait delays (approximate) |

<details>
<summary><b>📊 Original design flowcharts</b> (labels partly in Italian)</summary>
<br>
<div align="center">

**Main program**

<img src="docs/images/flowchart-main.jpg" alt="Main program flowchart" width="560">

| `openGate` | `closeGate` |
|:-:|:-:|
| <img src="docs/images/flowchart-open-gate.png" alt="openGate flowchart" width="300"> | <img src="docs/images/flowchart-close-gate.png" alt="closeGate flowchart" width="320"> |

</div>
</details>

## 🚀 Quick start

**Simulator (no hardware needed)**

1. Open the [Wokwi project](https://wokwi.com/projects/398968235634119681) and press ▶.
2. After the welcome messages, click a distance sensor and set it below **60 cm** to simulate a car.
3. Raise the distance again. The gate closes and the counter changes.

**Real board**

1. Wire the components as in the [table above](#-wiring).
2. Paste the contents of [`Code`](Code) into a new Arduino IDE sketch.
3. Select **Arduino Uno** and upload.

## 📁 Repository

| File | Contents |
|---|---|
| [`Code`](Code) | The full Arduino sketch |
| [`Implementazione`](Implementazione) | Pin connections |
| [`Wokwi`](Wokwi) | Simulator link and `diagram.json` |
| [`Description`](Description) | Project description (Italian and English) |
| [`Project`](Project) | Full report, a Word document (add `.docx` to open it) |

## 🛣️ Limitations and roadmap

| Today | Next step |
|---|---|
| `readLightLevel()` is written but never called, and the backlight is fixed at 5V | Drive the backlight from a PWM pin according to the light level |
| `customMillis()` always returns 0, so the light-reading timeout never fires | Use `millis()` |
| A missing echo reads as 0 cm, which counts as a car | Ignore zero readings |
| Gate movement blocks the loop, so one car is served at a time | Move to a non-blocking state machine |
| The space count resets on power-off | Store it in EEPROM |

---

<div align="center">

Made with ❤️ by **Juliano Sinaj**

</div>
