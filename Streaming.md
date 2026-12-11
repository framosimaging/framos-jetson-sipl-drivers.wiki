# Streaming

List the configs with `sudo nvsipl_query -l`. For the modes, see the
[release notes](Release-Notes-l4t-r39.2.1).

## nvsipl_camera

`nvsipl_camera` is NVIDIA's sample application for SIPL. It ships with the SIPL sources
(`sipl/samples/camera/`), installs to `/usr/sbin/`, and captures, processes and displays
both CoE and GMSL cameras. It is the quickest way to check that a camera streams. For all
options, run `nvsipl_camera -h` or see
[nvsipl_camera](https://docs.nvidia.com/jetson/archives/r39.2.1/DeveloperGuide/SD/CameraDevelopment/SIPLFramework/SIPL-for-L4T/SIPL-App-Development-Guide.html#nvsipl-camera)
in the NVIDIA SIPL App Development Guide.

```bash
sudo nvsipl_camera -c IMX900 -H -R -s -r 15                  # stream 15 s, print FPS every 2 s
sudo nvsipl_camera -c IMX900 -H -s -r 15 --egl-display       # on-screen preview
sudo nvsipl_camera -c IMX900 -H -s -r 15 \
     -N /var/nvidia/nvcam/settings/sipl/mono/                # mono sensor through the ISP
```

| Flag            | Purpose                                         |
|-----------------|-------------------------------------------------|
| `-c <config>`   | Config name                                     |
| `-H`            | Camera HAL, required for IMX900 configs         |
| `-R`            | Enable the RAW output                           |
| `-0 -1 -2`      | Disable ISP outputs 0, 1, 2 (RAW only)          |
| `-s`            | Print FPS every 2 s                             |
| `-r <s>`        | Stop after `<s>` seconds                        |
| `-N <folder>`   | Folder with `IMX900.nito`; needs a trailing `/` |
| `-v 4`          | Verbose logging                                 |
| `-f <prefix>`   | Write frames with `<prefix>`                    |
| `-W 5`          | Write 5 frames                                  |

**Mono sensor:** pass `-N /var/nvidia/nvcam/settings/sipl/mono/`. Without it, the ISP
uses the colour tuning and the image is magenta.

## Save and view frames

```bash
sudo nvsipl_camera -c IMX900 -H -R -r 5 -f test -K 40 -W 1
```

- `-f <prefix>`: write frames to files
- `-K <n>`: skip the first `n` frames, so that auto-exposure has settled
- `-W <n>`: number of frames to write

`out_0` is RAW12 and includes the embedded lines. `out_1` and `out_2` are the ISP
outputs. `nvsipl_camera` writes them as planar YUV 4:2:0, so view them with ffplay as
`yuv420p`:

```bash
ffplay -f rawvideo -pixel_format yuv420p -video_size 2048x1552 test_cam_0_out_1_frame_000000.yuv
```

Use the resolution of the config, for example `1024x720` for `IMX900_BIN2X2_MONO`.

## GStreamer

`nvsiplsrc` is NVIDIA's GStreamer source element for SIPL cameras on Jetson Thor, for
both CoE and GMSL. It creates one source pad per camera: `cam.src_0`, `cam.src_1`, and
so on. For more pipelines with NVIDIA's hardware-accelerated elements (conversion,
display, encoding), see
[Camera Capture Using nvsiplsrc](https://docs.nvidia.com/jetson/archives/r39.2.1/DeveloperGuide/SD/Multimedia/AcceleratedGstreamer.html#camera-capture-using-nvsiplsrc-coe-and-gmsl)
in the NVIDIA Accelerated GStreamer guide.

```bash
# Display
sudo -E gst-launch-1.0 nvsiplsrc config-name=IMX900 name=cam \
  cam.src_0 ! queue leaky=downstream max-size-buffers=4 ! \
  nvvidconv ! 'video/x-raw(memory:NVMM),width=1280,height=970,format=NV12' ! \
  nv3dsink sync=false

# Headless FPS check
sudo -E gst-launch-1.0 -e nvsiplsrc config-name=IMX900 num-buffers=200 name=cam \
  cam.src_0 ! queue leaky=downstream max-size-buffers=4 ! \
  fpsdisplaysink video-sink=fakesink text-overlay=false sync=false
```

- **Mono sensor:** `nvsiplsrc` has no property for the tuning file. Set
  `NITO_PATH=/var/nvidia/nvcam/settings/sipl/mono/` in the environment and keep it with
  `sudo -E`.
- **Custom config,** for example a lower frame rate: copy a JSON from
  `sipl/sipl-configs/` and give it a new `name` and `platformConfig`. Change `fps`, then
  pass `json-file=<file> config-name=<new name>`.

## Holoviz

[NVIDIA Holoscan](https://docs.nvidia.com/holoscan/) is an SDK for low-latency,
GPU-accelerated sensor processing pipelines. Holoviz is its visualizer, see
[Visualization](https://docs.nvidia.com/holoscan/sdk-user-guide/modules/visualization)
in the Holoscan SDK documentation.

The `sipl_player` example from
[Holoscan Sensor Bridge](https://github.com/nvidia-holoscan/holoscan-sensor-bridge) (HSB)
captures the camera through SIPL and shows it in a Holoviz window. Tested with HSB 2.7.0.

### Build the container (once)

```bash
git clone https://github.com/nvidia-holoscan/holoscan-sensor-bridge.git
cd holoscan-sensor-bridge
sh docker/build.sh --igpu
```

The container does not include the IMX900 driver. In `docker/demo.sh`, add this line to
the `docker run` options, so the container uses the driver installed on the Jetson:

```bash
    -v /usr/lib/nvsipl_drv:/usr/lib/nvsipl_drv:ro \
```

### Run

Use a terminal on the Jetson desktop, local or through NoMachine, so the window can open:

```bash
xhost +si:localuser:root
cd holoscan-sensor-bridge
sh docker/demo.sh
# inside the container:
python3 examples/sipl_player.py --camera-config IMX900
```

## Tips

- **Stop with Ctrl+C, never Ctrl+Z.** A suspended run keeps its CoE channel. Later runs
  then fail with `Device with 192.168.0.2 not found` or `No DMA chans left` in `dmesg`.
  To find leftover runs, use `ps -eo pid,stat,cmd | grep -E 'nvsipl|gst-launch'`.
- **SIPL errors go to the system journal,** not to the terminal:
  `sudo journalctl --since "10 min ago" | grep "nvsipl_camera\["`.
