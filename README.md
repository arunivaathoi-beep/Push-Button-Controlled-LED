# Push-Button-Controlled-LED
Arduino-based Push Button Controlled LED using Wokwi Simulator.
Push Button Controlled LED using Arduino

Project Overview

This is a beginner-level Arduino project that controls an LED using a push button.

When the push button is pressed, the LED turns ON. When the button is released, the LED turns OFF.

Components Required

- Arduino UNO
- Push Button
- LED
- 220 Ohm Resistor
- Wokwi Simulator

Circuit Connections

Component| Arduino Pin
Push Button| Pin 2
LED Anode (+)| Pin 13
LED Cathode (-)| GND through 220Ω resistor
Push Button other terminal| GND

Arduino Code

int button = 2;
int led = 13;

void setup() {
  pinMode(button, INPUT_PULLUP);
  pinMode(led, OUTPUT);
}

void loop() {
  int state = digitalRead(button);

  if (state == LOW) {
    digitalWrite(led, HIGH);
  }
  else {
    digitalWrite(led, LOW);
  }
}

Working Principle

- The Arduino reads the push button state using "digitalRead()".
- When the button is pressed, the input becomes LOW.
- The LED turns ON.
- When the button is released, the input becomes HIGH.
- The LED turns OFF.

Simulation

The project was designed and tested using the Wokwi Arduino Simulator.

Learning Outcomes

- Understanding Arduino digital input and output.
- Learning "pinMode()", "digitalRead()" and "digitalWrite()".
- Understanding the use of "INPUT_PULLUP".
- Learning basic conditional statements in Arduino programming.

https://wokwi.com/projects/484023343586297857
