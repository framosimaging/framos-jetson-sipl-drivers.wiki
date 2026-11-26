# Trigger modes

In normal mode, the sensor starts each frame from its own timing. In a trigger mode,
a pulse on XTRIG starts each frame. The pulse comes from an external source, such as a
function generator.

For how the trigger modes work on Sony global shutter sensors, see the FRAMOS guide
[Multi Sensor Synchronization: SONY Global Shutter Sensors](https://docs.framos.com/en/latest/FSMEcosystem/ApplicationGuides/MultiSensorSynchronization_GlobalShutterSensors.html).

Each trigger mode works in only one [sync role](Synchronization):

| Mode       | `IMX900_TRIGGER_MODE` | Line timing (XHS)          | Role       |
|------------|-----------------------|----------------------------|------------|
| Normal     | not set or `0`        | internal                   | any        |
| Sequential | `1`                   | external, on the XHS input | target     |
| Fast       | `2`                   | internal                   | controller |

## Config examples

| Mode       | Configs                                       |
|------------|-----------------------------------------------|
| Normal     | all                                           |
| Sequential | `IMX900_J5_SEQ`                               |
| Fast       | `IMX900`, `IMX900_BIN2X2_MONO`, `IMX900_CAM1` |

## Run

```bash
# Fast: trigger signal on J5
sudo IMX900_TRIGGER_MODE=2 nvsipl_camera -c IMX900 -H -R -0 -1 -2 -s -r 10

# Sequential: trigger signal and external XHS on J5
sudo IMX900_TRIGGER_MODE=1 nvsipl_camera -c IMX900_J5_SEQ -H -R -0 -1 -2 -s -r 10
```

- Put the variable after `sudo`, because `sudo` drops the environment.
- The log shows `trigger mode NORMAL/SEQUENTIAL/FAST` for each camera.
- `IMX900_J5_SEQ` makes J5 a target. Don't pass `-m 0x11`.


