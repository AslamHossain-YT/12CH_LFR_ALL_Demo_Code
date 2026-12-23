# How the code works

This repo is a grab-bag of demo sketches for a 12-channel line-follower build: sensor-reading demos (using two different multiplexing schemes), full PID line-follow demos for Nano/ESP32 with two motor-driver types, and a separate pair of wheel-encoder demos.

## Reading 12 sensors with only 2 digital pins — `74HC_Sensor_Reading_12CH_Nano` / `_ESP32`
Unlike the 14/8-channel builds elsewhere in this channel (which use a 74HC4067 with 4 select pins for every sensor), this board uses **four 74HC157 2-to-1 multiplexers**, each handling a pair of inputs through one shared analog pin (`inputsenA`–`inputsenD`), switched by just **2** select pins (`selectsenA`/`selectsenB`). `Read_ADC()` walks all 4 combinations of the two select pins (00/01/10/11) and reads whichever analog pins are valid in that combination, placing each result into the right slot of `sensorADC[0..11]` — the mapping looks irregular because it's wired to match the physical sensor order on the board, not a simple counting sequence. `read()` then thresholds each value (against a single global `threshold`, not per-sensor) into `sensorDigital[]`, and builds the same `sensorWeight`/`sumOnSensor`/`bitSensor` summary values used throughout this channel's other line-follower code.

## `12_CH_16CH_MUX_BTS7960_MUX_DEMO_PID_NANO` / `_ESP32`
Full PID line followers for 12 sensors, following the same pattern used elsewhere in this channel:
- `error = center_position (65) - line_position`, correction = `error*kp + (error-previous_error)*kd`, applied as `base_speed ± correction` to each motor.
- Calibration spins the robot through alternating sweeps recording each sensor's min/max, storing the midpoint (`Reference_ADC`) in EEPROM.
- The **NANO** version drives motors directly on PWM-capable digital pins (3/5/6/9) with a single pin per direction (no separate speed pin). The **ESP32** version (`..._L298_FNG_MUX...` and `..._BTS7960_MUX...`) instead targets BTS7960 drivers, using the ESP32's `ledc` hardware PWM channels.
- 3 push buttons (10/11/12) choose calibration vs. line-follow vs. other test modes, the same button-only control scheme (no OLED) seen in this channel's earlier line-follower parts.

## Wheel encoders — `Encoder Demo/encoder_esp32.ino` and `Encoder Demo Part-02/Source_Code.ino`
Both read quadrature encoders on the drive motors to measure how far each wheel has actually turned:
- Each encoder has two signal wires (A/B); `decodeQuadrature(last, current)` compares the previous 2-bit state to the current one against the known valid quadrature transitions to decide whether the wheel moved +1 or -1 pulse. This runs continuously in a background FreeRTOS task pinned to core 0 (`xTaskCreatePinnedToCore`), so it keeps counting accurately even while `loop()` (on core 1) is busy doing other things.
- `encoder_esp32.ino` just prints the running left/right pulse counts to Serial — use this first to see how many pulses correspond to one wheel rotation or one measured distance.
- `Encoder Demo Part-02/Source_Code.ino` builds on that to do **precise distance-based movement**: pressing `button1` resets the pulse counters, drives both motors backward, and keeps running until the average of the two encoder counts reaches `target_pulse` (200, adjustable) — then stops. This is how you make the robot reverse (or, by changing the motor command, move forward/turn) a specific, repeatable distance instead of using a timed `delay()`.

## Picking the right files
Start with a `74HC_Sensor_Reading_*` sketch to verify your 12-sensor array wiring, use an `Encoder Demo` sketch to characterize your encoders, then move to the `12_CH_16CH_MUX_*_PID_*` sketch matching your board (Nano/ESP32) and motor driver.
