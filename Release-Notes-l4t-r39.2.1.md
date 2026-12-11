# Release Notes l4t-r39.2.1

## Supported sensors and platforms, CoE

| Framos Sensor module | Jetson AGX Thor, CoE | Colour | Mono |
|----------------------|----------------------|--------|------|
| IMX900               | +                    | +      | +    |

- **Platform:** [NVIDIA Jetson AGX Thor Developer Kit](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-thor/), JetPack 7.2.1 (L4T 39.2.1)
- **Sensor bridge:** [Lattice CPNX100-ETH-SENSOR-BRIDGE](https://www.latticesemi.com/products/designsoftwareandip/intellectualproperty/referencedesigns/referencedesigns05/lattice-nvidia-edge-ai) (`hololink-lite`), 1 or 2 cameras on
  connectors J5 and J6
- **Link:** bridge SFP+ port to the AGX Thor's QSFP port

## Driver features

| Feature                               | IMX900 | Details                                                            |
|---------------------------------------|:------:|--------------------------------------------------------------------|
| Gain                                  |   +    | Set by SIPL auto-exposure or manual through the ISP nito file      |
| Exposure                              |   +    | Set by SIPL auto-exposure or manual through the ISP nito file      |
| Frame rate                            |   +    | `fps` in the platform config, 1.5 fps up to the mode maximum       |
| Conversion gain                       |   +    | [Conversion gain](Conversion-gain)                                 |
| Controller/Controller synchronization |   /    |                                                                    |
| Controller/Target synchronization     |   +    | [Synchronization](Synchronization)                                 |
| Fast trigger mode                     |   +    | External XTRIG signal, see [Trigger modes](Trigger-modes)          |
| Sequential trigger mode               |   +    | External XTRIG and XHS signals, see [Trigger modes](Trigger-modes) |


**+** supported on sensor and implemented in driver &nbsp;·&nbsp;
**-** supported on sensor but not implemented in driver &nbsp;·&nbsp;
**/** not supported on sensor

## ISP tuning (NITO file)

The IMX900 NITO file contains these tuned ISP blocks for lens M12-L102B:

| ISP block                     | Tuned |
|-------------------------------|:-----:|
| Lens shading correction (LSC) |   +   |
| Colour correction (CC)        |   +   |
| Optical black (OB)            |   +   |
| Auto white balance (AWB)      |   +   |
| Auto exposure (AE)            |   +   |
| Gamma / tone                  |   +   |
| Saturation                    |   +   |

Note: mono nito file is not tuned.

## Implemented resolutions and frame rates

### IMX900

4 CSI lanes, 891 Mbps per lane, RAW12.

| CONFIG               | RESOLUTION | MOD-DESCRIPTION      | SENSOR       | FPS - 4lane/12b |
|----------------------|------------|----------------------|--------------|-----------------|
| `IMX900`             | 2048x1552  | FULL-PIX             | colour, mono | 72.07           |
| `IMX900_BIN2X2_MONO` | 1024x720   | 2x2 AVERAGING + CROP | mono         | 160.02          |


## Examples how to set other sipl settings
More configs use the full-pixel mode with other camera setups:

| CONFIG | Setup | Guide |
|---|---|---|
| `IMX900_CAM1`      | one camera on J6                         | [Two cameras](Two-cameras) |
| `IMX900_DUAL`      | J5 + J6, free-running                    | [Two cameras](Two-cameras) |
| `IMX900_DUAL_SYNC` | J5 + J6, J6 frame-locked to J5           | [Synchronization](Synchronization) |
| `IMX900_J5_SEQ`    | one camera on J5, sequential trigger     | [Trigger modes](Trigger-modes) |

The `IMX900` and `IMX900_BIN2X2_MONO` configs use J5.

## Known limitations and issues

- Because of current SIPL limitations, the 1920x1080 crop and 1/2 subsampling modes (colour and mono) are not available yet. Because of other limitations, the drivers for the other FSM:GO sensors (IMX662, IMX676, IMX678/IMX838) are not available yet either. They will be available in future releases.
- Binning runs at up to 160 fps. The sensor and link reach 250 fps with RAW output only,
  but the ISP drops frames above about 150 fps.
- A mono sensor needs the separate mono ISP tuning file (`-N` or `NITO_PATH`). Without it, the
  ISP output is magenta. See [Streaming](Streaming).
- Trigger mode and conversion gain are set with environment variables. The value
  applies to every IMX900 camera in the process and is read only once, at start.
- GStreamer can hang on exit. If it does, stop it with Ctrl+C, never Ctrl+Z (see
  [Streaming](Streaming)).

## Notes

- The platform configs are built into the driver library. The JSON files in
  `sipl/sipl-configs/` are reference copies.
