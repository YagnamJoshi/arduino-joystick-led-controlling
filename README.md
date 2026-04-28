# 🎮 Arduino Joystick Direction LEDs

A beginner-friendly Arduino project that reads joystick input and lights up LEDs based on movement direction (Up, Down, Left, Right).

---

## 📌 Features
* **Real-time Detection:** Instant joystick direction sensing.
* **LED Feedback:** Dedicated LED indication for each cardinal direction.
* **Simple Logic:** Uses straightforward threshold-based filtering.
* **Beginner Friendly:** Easy to build, understand, and modify.

---

## 🛠️ Components Required
* **Arduino Uno** (or any compatible board)
* **Analog Joystick Module** (e.g., KY-023)
* **4 × LEDs**
* **4 × 220Ω Resistors**
* **Breadboard**
* **Jumper Wires**

---

## 🔌 Circuit Connections

### Joystick Module
| Joystick Pin | Arduino Pin |
| :--- | :--- |
| **VRx** | A1 |
| **VRy** | A0 |
| **VCC** | 5V |
| **GND** | GND |

### LEDs
| LED Direction | Arduino Pin |
| :--- | :--- |
| **Up** | Pin 6 |
| **Down** | Pin 7 |
| **Left** | Pin 8 |
| **Right** | Pin 9 |

> [!IMPORTANT]
> **Warning:** Always use a 220Ω resistor in series with each LED to prevent permanent damage to the LED or the Arduino pins.

---

## ⚙️ How It Works
The joystick uses two potentiometers to output analog values ranging from **0 to 1023**:
* **Center Position:** Approximately 512 on both axes.
* **Movement:** Shifting the stick moves values toward 0 or 1023.

### Direction Logic
| Direction | Condition |
| :--- | :--- |
| ⬆️ **Up** | `UD > 1000` |
| ⬇️ **Down** | `UD < 50` |
| ⬅️ **Left** | `LR < 50` |
| ➡️ **Right** | `LR > 1000` |
| 🎯 **Center** | All LEDs OFF |

---

## 💻 Code

```cpp
const int LRpin = A1; 
const int UDpin = A0; 

const int upLedPin = 6;
const int downLedPin = 7;
const int leftLedPin = 8;
const int rightLedPin = 9;

int LR;
int UD;

void setup() {
  Serial.begin(9600);

  pinMode(upLedPin, OUTPUT);
  pinMode(downLedPin, OUTPUT);
  pinMode(leftLedPin, OUTPUT);
  pinMode(rightLedPin, OUTPUT);
}

void loop() {
  LR = analogRead(LRpin);
  UD = analogRead(UDpin);

  if (UD < 50 && LR > 450 && LR < 550) {
    digitalWrite(downLedPin, HIGH);
  }
  else if (UD > 1000 && LR > 450 && LR < 550) {
    digitalWrite(upLedPin, HIGH);
  }
  else if (LR < 50 && UD > 450 && UD < 550) {
    digitalWrite(leftLedPin, HIGH);
  }
  else if (LR > 1000 && UD > 450 && UD < 550) {
    digitalWrite(rightLedPin, HIGH);
  }
  else {
    digitalWrite(downLedPin, LOW);
    digitalWrite(upLedPin, LOW);
    digitalWrite(leftLedPin, LOW);
    digitalWrite(rightLedPin, LOW);
  }
}
```

## 🚀 Getting Started
Assemble the circuit following the connection table above.

Connect your Arduino to your computer via USB.

Open the Arduino IDE and paste the code provided.

Upload the code to your board.

Test it! Move the joystick and watch the LEDs react.

## ⚠️ Notes
Sensitivity: Joystick readings can vary. If LEDs don't light up, check the Serial Monitor and adjust the threshold values.

Deadzone: The logic includes a range (450-550) to prevent the LEDs from flickering when the joystick is idle.

## 💡 Future Improvements
Detect diagonal directions.

Add an OLED/LCD display for direction output.

Implement smoother control using averaging.

Upgrade to WiFi control using ESP8266/ESP32.

## 📜 License
This project is open-source and free to use for learning and hobbyist projects.
