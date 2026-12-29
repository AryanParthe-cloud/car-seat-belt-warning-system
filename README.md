# car-seat-belt-warning-system
Car seat belt warning system using AND and NOT gates, with an Circuit verse simulation and  animated simulation
# 🚗 Car Seat Belt Warning System

A simple digital electronics project that warns the driver when the car is **ON** but the seat belt is **not fastened**.

## 💡 How It Works
**LED = Ignition AND (NOT Seat Belt)**

The NOT gate detects an open seat belt. The AND gate turns on the LED only if the ignition is also on.

## 🧰 Components
- 7404 NOT gate and 7408 AND gate ICs
- LED and 3 × 330 Ω resistors
- 2 switches
- 9 V battery with 7805 voltage regulator
- 33 µF and 0.1 µF capacitors
- Breadboard and jumper wires

## 📊 Truth Table
| Ignition | Seat Belt Fastened | Warning LED |
|:---:|:---:|:---:|
| 0 | 0 | OFF |
| 0 | 1 | OFF |
| 1 | 0 | **ON** ⚠️ |
| 1 | 1 | OFF |

## 🔌 Circuit Design
![Circuit diagram](circuit.png)

## 🎬 Simulation
Download `index.html` and open it in a web browser to see the animated car, live circuit and truth table.

## 📁 Project Files
| File | Description |
|---|---|
| `index.html` | Animated simulation |
| `circuit.png` | Circuit screenshot |
| `components.csv` | CSV file of the circuit |
| `presentation.pptx` | Project presentation |
