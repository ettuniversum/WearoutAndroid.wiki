# Welcome to the WearoutAndroid Notes Page

## BLE Bluetooth Connectivity Java Android App

The Android Developer bluetooth java example is out of date. Attempted to resolve gradle and java SDK versions to the latest, upon update the gradle version required for bluetooth scanning permissions for Android 13 Teramisu phone results in Java SDK being deprecated

## BLE Bluetooth Kotlin Android App

The example kotlin app with open-source bluetooth library crashes on call back to the open-source library

**Is there a kotlin example app from android developers?**

## Kable Open-Source Kotlin
(https://github.com/JuulLabs/kable)

Open-source kotlin was successful after setting SensorTag.Scanner.filters to null; in SensorTag.kt

SensorViewModel is crashing. The period slider is rendered and the display reads "Connecting" before crashing.

* SensorActivity.OnCreate() appears to be functioning properly
   * Call from ComponentActivity to SensorViewModel
* SensorViewModel constructor
     - autoconnect - success
     ....
     - init var data; [scan](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/scan.html) is appending to a list. Not to be confused with scanning on BLE. 



