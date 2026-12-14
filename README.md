# Arduino Robotics Projects

Two early Arduino robotics projects, arranged as standalone sketches.

| Sketch | What it does |
| --- | --- |
| [Sumo robot](sumo-robot/) | Calibrates reflectance sensors, measures distance with an ultrasonic sensor, and controls drive motors for a robot sumo ring. |
| [Differential-drive rover](differential-drive-rover/) | Drives two motor channels through forward, reverse, turning, and stop routines. |

Open the sketch in its own folder in the Arduino IDE. The sumo robot compiles for Arduino Mega 2560 and the rover compiles for Arduino Uno with Arduino AVR Boards 1.8.8. The sketches keep their original pin assignments and motor logic. Hardware behavior has yet to be reverified.
