# Circuit Diagram

## Arduino Uno and HC-SR04 Connections

| HC-SR04 Pin | Arduino Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| TRIG | Digital Pin 10 |
| ECHO | Digital Pin 11 |

## Working
The sensor sends ultrasonic waves.
The waves reflect from an object.
Arduino calculates the distance using
the echo travel time.
