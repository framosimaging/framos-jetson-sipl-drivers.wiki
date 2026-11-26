# Conversion gain

The IMX900 has a low (LCG) and a high (HCG) conversion gain.

## Which one to use

| Conversion gain    | Use it for                                      | Trade-off                                 |
|--------------------|-------------------------------------------------|-------------------------------------------|
| Low (LCG), default | Bright or high-contrast scenes                  | More noise in dark areas                  |
| High (HCG)         | Low light, when auto-exposure runs at high gain | Saturates earlier, highlights clip sooner |

With HCG, each electron gives a larger voltage at the pixel, so noise added later in the
readout matters less and dark images are cleaner. The cost is a smaller usable full-well
capacity.

Stay on LCG unless the scene is dark and the image is noisy at high gain, then try HCG.

## Run

```bash
sudo IMX900_CONVERSION_GAIN=1 nvsipl_camera -c IMX900 -H -R -s -r 15
sudo IMX900_CONVERSION_GAIN=1 gst-launch-1.0 nvsiplsrc config-name=IMX900 ...
```

| `IMX900_CONVERSION_GAIN` | Result                          |
|--------------------------|---------------------------------|
| not set or `0`           | low conversion gain (default)   |
| `1`                      | high conversion gain            |
| anything else            | fails at start with an error    |

- Put the variable after `sudo`, because `sudo` drops the environment.
- The log shows `conversion gain LOW/HIGH` for each camera.

## High conversion gain

The minimum gain is 3 dB, as in the FRAMOS V4L2 driver. 

