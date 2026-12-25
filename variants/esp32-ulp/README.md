# ESP32-ULP

A variant of the ESP32 envelope that supports the ultra-low-power
coprocessor (ULP) of the original ESP32. Use this variant for programs
that use `ulp.spawn` of the `esp32.ulp` library.

The ULP continues to run while the main processor is in deep sleep. It
can count pulses, supervise a voltage, or read a sensor, and only wake
the main processor when that is necessary.

The variant reserves 2 KB of the RTC slow memory for the program that runs
on the ULP and its variables. Everything else is the same as in the ESP32
variant.

This variant only works with the original ESP32. The ESP32-S2, ESP32-S3, and
ESP32-C6 have different coprocessors.
