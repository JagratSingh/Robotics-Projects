# Robotics projects

Arduino robots and electronics I built while studying electronics engineering. Each of these four
has its code and a video of it working.

<table>
  <tr>
    <td width="50%" valign="top"><a href="Projects/Hand%20Following%20Robot"><img src="docs/hand-following.gif" width="100%" alt="A small four-wheeled robot rolling after an open hand"></a><br><b><a href="Projects/Hand%20Following%20Robot">Hand following robot</a></b><br>Drives towards your hand, turns with it, and stops when it gets close. One ultrasonic sensor and two side sensors.</td>
    <td width="50%" valign="top"><a href="Projects/Obstacle%20Avoidance%20Car"><img src="docs/obstacle-avoiding.gif" width="100%" alt="A robot car turning its sensor from side to side in front of a notebook"></a><br><b><a href="Projects/Obstacle%20Avoidance%20Car">Obstacle avoiding car</a></b><br>Stops 15 cm from an obstacle, backs up, looks both ways and takes the side with more room. One ultrasonic sensor on a servo.</td>
  </tr>
  <tr>
    <td valign="top"><a href="Projects/App%20Controlled%20Car"><img src="docs/phone-control.gif" width="100%" alt="A robot car driven from a phone app"></a><br><b><a href="Projects/App%20Controlled%20Car">Phone controlled car</a></b><br>Drives in eight directions from a phone over Bluetooth, with lights and a horn.</td>
    <td valign="top"><a href="Projects/Door%20Lock"><img src="docs/door-lock.gif" width="100%" alt="A hand typing a code on a keypad until a servo opens the latch and a green light comes on"></a><br><b><a href="Projects/Door%20Lock">Keypad door lock</a></b><br>The right code turns a servo to open the latch and switches the light from red to green.</td>
  </tr>
</table>

## Also here

- [LEDs over Bluetooth](Projects/Controlling%20LED_s%20Using%20HC-05%20Bluetooth%20Module): five lights
  switched on and off through an HC-05 module.
- [Tesla coil](Projects/Tesla%20Coil): photo and video.
- [Face recognition](Projects/Vision%20system%20to%20Recognize%20Faces): two Python scripts that train
  and run an OpenCV face recognizer. The training photos are not included.
- [Practice website](Projects/Site-1): a college site in plain HTML and CSS.

## Build one

Open the `.ino` file in the Arduino IDE and upload it to your board. The pin numbers are at the top
of each file.

| Project | Libraries |
|---|---|
| Hand following robot, obstacle avoiding car | `AFMotor` (motor shield), `Servo` |
| Phone controlled car | `AFMotor`, `SoftwareSerial` |
| Keypad door lock | `Keypad`, `Servo` |
| LEDs over Bluetooth | none |
