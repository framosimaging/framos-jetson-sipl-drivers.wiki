# Two cameras

The sensor bridge has two camera connectors, J5 and J6. Both cameras use the same
SFP+ link, port 0 (`192.168.0.2`). For the network setup, see [Installation](https://github.com/framosimaging/framos-jetson-sipl-drivers#2-installation).

| Config         | J5 | J6 | Notes                           |
|----------------|----|----|---------------------------------|
| `IMX900`       | +  |    |                                 |
| `IMX900_CAM1`  |    | +  |                                 |
| `IMX900_DUAL`  | +  | +  | free-running, not synchronized  |

To frame-lock the two cameras, see [Synchronization](Synchronization).

## Run

```bash
sudo nvsipl_camera -c IMX900_CAM1 -H -R -s -r 15     # J6 only
sudo nvsipl_camera -c IMX900_DUAL -H -R -s -r 15     # J5 + J6
```

In GStreamer, each camera has its own pad:

```bash
sudo -E gst-launch-1.0 nvsiplsrc config-name=IMX900_DUAL name=cam \
  cam.src_0 ! queue ! fakesink \
  cam.src_1 ! queue ! fakesink
```

To display the cameras, replace each `fakesink` with the display chain from
[Streaming](Streaming).

Each camera logs whether it is colour or mono:

```
[IMX900 module] chromacity reg = 0x70 -> COLOUR sensor
```

## Limitations

- The ISP tuning file is selected per process, not per camera. With one mono and one
  colour camera, one of the two ISP outputs gets the wrong tuning. Use RAW output for
  mixed pairs.
- With ISP outputs enabled, `nvsipl_camera` drops 2–8 % of frames on two cameras.
  RAW-only runs and GStreamer showed no drops.
- The bridge address in the configs is `192.168.0.2`, which is SFP+ port 0. With the
  cable in port 1, the bridge is not found.
