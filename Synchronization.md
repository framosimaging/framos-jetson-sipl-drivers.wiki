# Synchronization

Two IMX900 cameras on one sensor bridge can be frame-locked:

- **Controller (J5)** runs on its own timing and drives the XVS (frame) and XHS (line)
  sync signals.
- **Target (J6)** takes XVS and XHS as inputs, so each of its frames starts on the
  controller's XVS.

Sony and FRAMOS call these roles master and slave.

For how synchronization works on Sony global shutter sensors, see the FRAMOS guide
[Multi Sensor Synchronization: SONY Global Shutter Sensors](https://docs.framos.com/en/latest/FSMEcosystem/ApplicationGuides/MultiSensorSynchronization_GlobalShutterSensors.html).

## Run

```bash
sudo nvsipl_camera -c IMX900_DUAL_SYNC -H -R -s -r 15        # no -m mask

sudo -E gst-launch-1.0 nvsiplsrc config-name=IMX900_DUAL_SYNC name=cam \
  cam.src_0 ! queue ! fakesink \
  cam.src_1 ! queue ! fakesink
```

Each camera logs its role at start:

```
[IMX900 module]   sync role CONTROLLER
[IMX900 module]   sync role TARGET: XVS/XHS inputs
```

All other configs (`IMX900`, `IMX900_CAM1`, `IMX900_DUAL`, …) are free-running.

## How the role is chosen

In the platform config, the camera with `sensorGroup > 0` is the target. In
`IMX900_DUAL_SYNC`:

| Camera | `deviceIndex` | `sensorGroup` | Role       |
|--------|---------------|---------------|------------|
| J5     | 0             | 0             | controller |
| J6     | 1             | 1             | target     |

## Check the lock

`nvsipl_camera` can't show the sync for IMX900: its sync monitor prints nothing. Compare
the frame timestamps instead:

```bash
sudo nvsipl_camera -c IMX900_DUAL_SYNC -H -R -0 -1 -2 -r 15 -k sync
# -> sync_cam_8_out_0.csv, sync_cam_9_out_0.csv
```

The values divided by 32 are µs. Pair each J5 frame with the nearest J6 frame and skip
the first second.

| Config             | Offset J6 − J5             | Over time                   |
|--------------------|----------------------------|-----------------------------|
| `IMX900_DUAL`      | different on each run      | drifts about 1.3 µs/s       |
| `IMX900_DUAL_SYNC` | about 131 µs or 215 µs     | constant, no drift          |

