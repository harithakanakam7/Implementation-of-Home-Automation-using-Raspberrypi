# Implementation of Home Automation using Raspberry Pi

## AIM
To implement a home automation system using Raspberry Pi Pico to control lighting, door access, security alarms, and fan operation using push buttons.

## SCENARIO
A smart room automation system is developed using Raspberry Pi Pico, where different appliances are controlled independently using push buttons. The user can switch the light ON/OFF, open and close the door using a servo motor, activate a security alarm using a buzzer, and control a fan using a stepper motor. This system demonstrates basic home automation using embedded programming.

## COMPONENTS REQUIRED

### HARDWARE:
- Raspberry Pi Pico
- Push Buttons – 4
- LED
- Servo Motor
- Buzzer
- Stepper Motor
- A4988 Stepper Motor Driver
- Breadboard
- Jumper Wires
- External Power Supply

### SOFTWARE:
- MicroPython
- Thonny IDE

## PIN CONNECTIONS

| Component | Raspberry Pi Pico Pin |
|---|---|
| Push Button 1 (Light) | GP2 |
| Push Button 2 (Door) | GP3 |
| Push Button 3 (Alarm) | GP4 |
| Push Button 4 (Fan) | GP5 |
| LED | GP15 |
| Servo Motor | GP16 |
| Buzzer | GP17 |
| Stepper STEP | GP18 |
| Stepper DIR | GP19 |
| Stepper ENABLE | GP20 |

## PROCEDURE

1. Connect four push buttons to GPIO pins GP2, GP3, GP4, and GP5 of the Raspberry Pi Pico.
2. Connect an LED to GP15 for lighting control.
3. Connect the servo motor signal pin to GP16 for door opening and closing.
4. Connect the buzzer to GP17 for security alarm indication.
5. Connect the stepper motor driver pins STEP, DIR, and ENABLE to GP18, GP19, and GP20 respectively.
6. Write the MicroPython program using Thonny IDE.
7. Configure all GPIO pins and initialize the servo motor PWM signal.
8. Run the program and press the corresponding push buttons to control the devices.
9. Observe the device operations and status messages in the Thonny console.

## WORKING PRINCIPLE

The system operates using four independent push buttons:

1. **Light Control:** Button 1 toggles the LED between ON and OFF states.
2. **Door Control:** Button 2 rotates the servo motor to 90° to open the door and returns it to 0° to close the door.
3. **Security Alarm:** Button 3 switches the buzzer ON or OFF.
4. **Fan Control:** Button 4 enables or disables the stepper motor through the motor driver. Continuous step pulses are generated while the fan is ON.

A debounce mechanism is implemented to prevent multiple detections from a single button press.

## OUTPUT
<img width="1918" height="1091" alt="image" src="https://github.com/user-attachments/assets/1afafc7b-4995-4954-b7b5-eb6de89b04a8" />


## RESULT

The home automation system was successfully implemented using Raspberry Pi Pico and MicroPython. The LED, servo motor, buzzer, and stepper motor were controlled independently using four push buttons, demonstrating the basic operation of a smart home automation system.
