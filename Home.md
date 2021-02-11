# Welcome to the STEEMDEX wiki!

STEEMDEX is a Bluetooth keyboard, which is used the ESP32 module to act as a Bluetooth keyboard but you might change it to another device eg: a mouse or gamepad.

## Library 

 * [ESP32-BLE-Keyboard](https://github.com/T-vK/ESP32-BLE-Keyboard)
 * [ESP32-BLE-Mouse](https://github.com/T-vK/ESP32-BLE-Mouse)
 * [ESP32-BLE-Gamepad](https://github.com/lemmingDev/ESP32-BLE-Gamepad)

## Installation

 * Make sure use can use ESP32 with Arduino IDE.
 * Download a [ESP32-BLE-Keyboard](https://github.com/T-vK/ESP32-BLE-Keyboard/releases).
 * In the Arduino IDE go to Sketch > Include Library > Add .ZIP Library... and select the file you just download.
 * Now you can edit [STEEMDEX firmware](https://github.com/anoochit/steemdex/tree/main/firmware)

## How to change your shortcut key

After you already have installed an ESP32-BLE-Keyboard library, you can edit firmware. The code is has a basic pattern to send a key via BLE for example button 01 sends a keystroke ALT+F1.

```c
    if (digitalRead(buttonPin01) == HIGH) {
      //If the button pin is pressed (since it is pulled down, it is pressed when it is high
      if (oldPinState01 == LOW) {
        //if the old Pin state was LOW and the button pin is HIGH than...
        //send key stroke
        bleKeyboard.press(KEY_LEFT_ALT);
        bleKeyboard.press(KEY_F1);
        Serial.println("Button 1 pressed");
        delay(100);
        bleKeyboard.releaseAll();
      }
      oldPinState01 = HIGH;
    } else {
      oldPinState01 = LOW;
    }
```

You might change a keystroke in this line for example sends a keystroke ALT+F13.

```c
    bleKeyboard.press(KEY_LEFT_ALT);
    bleKeyboard.press(KEY_F13);
```

