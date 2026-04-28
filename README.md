🎮 Arduino Joystick Direction LEDs

A beginner-friendly Arduino project that reads joystick input and lights up LEDs based on movement direction (Up, Down, Left, Right).

📌 Features
Real-time joystick direction detection
LED indication for each direction
Simple threshold-based logic
Easy to build and understand
🛠️ Components Required
Arduino Uno (or compatible board)
Analog joystick module
4 × LEDs
4 × 220Ω resistors
Breadboard
Jumper wires
🔌 Circuit Connections
Joystick Module
VRx → A1
VRy → A0
VCC → 5V
GND → GND
LEDs
Up LED → Pin 6
Down LED → Pin 7
Left LED → Pin 8
Right LED → Pin 9

⚠️ Use a resistor with each LED to prevent damage.

⚙️ How It Works

The joystick outputs analog values between 0 and 1023:

Center position ≈ 512
Movement changes values toward 0 or 1023

The program checks value ranges:

Direction	Condition
⬆️ Up	UD > 1000
⬇️ Down	UD < 50
⬅️ Left	LR < 50
➡️ Right	LR > 1000
🎯 Center	All LEDs OFF
💻 Code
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
🚀 Getting Started
Assemble the circuit as described
Open Arduino IDE
Upload the code to your board
Move the joystick and observe LED responses
⚠️ Notes
Joystick readings may vary slightly—adjust thresholds if needed
Avoid relying on exact values like 0 or 1023
Ensure proper wiring to prevent incorrect behavior
💡 Future Improvements
Detect diagonal directions
Add OLED/LCD display for direction output
Implement smoother control using averaging
Upgrade to WiFi control using ESP8266/ESP32
📜 License

Open-source and free to use for learning and projects.
