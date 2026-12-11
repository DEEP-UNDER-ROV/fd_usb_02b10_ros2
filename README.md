# FD-USB-02B10 Underwater Binocular USB Camera ROS2 Wrapper

ROS 2 C++ driver and image publisher for the **FD-USB-02B10 Underwater Binocular USB Camera**. Captures hardware-compressed MJPEG streams via V4L2, splits side-by-side stereo frames into synchronized left and right topics, and supports live parameter reconfiguration and automatic USB reconnection at runtime.

![fd-usb-02b10-demo](https://github.com/user-attachments/assets/fccd5800-871c-4fdc-a4d6-6039095eed6d)

---

## Features

* **Stereo & Mono Modes:** Automatically configures double-width V4L2 capture in stereo mode and splits frames into synchronized left and right image streams.
* **`image_transport` Support:** Publishes using `image_transport` with `SensorDataQoS` (`best_effort`), enabling compressed/theora transport plugins out of the box.
* **Dynamic Runtime Reconfiguration:** Change resolution, FPS, exposure mode, manual exposure time, or image flip on the fly via `ros2 param set` or `rqt_reconfigure` without restarting the node.
* **Automatic Camera Recovery:** Detects empty frames or USB disconnects and automatically re-establishes the V4L2 stream once the device reconnects.

---

## Dependencies

* **ROS 2** (Humble, Jazzy, etc)
* `rclcpp`
* `sensor_msgs`
* `cv_bridge`
* `image_transport`
* `OpenCV` (`libopencv-dev`)

---

## Installation & Build

1. **Clone the repository into your ROS 2 workspace:**
   ```bash
   cd ~/ros2_ws/src
   git clone https://github.com/DEEP-UNDER-ROV/fd_usb_02b10_ros2.git
   ```

2. **Install ROS dependencies:**
   ```bash
   cd ~/ros2_ws
   rosdep install --from-paths src --ignore-src -r -y
   ```

3. **Build the package:**
   ```bash
   colcon build --packages-select fd_usb_02b10_ros2
   source install/setup.bash
   ```

---

## Camera udev Rules Setup

To grant non-root `video` group permissions and bind the camera (`1bcf:0b15`) to a persistent `/dev/fd-usb-02b10` symlink:

**Option 1: Using ROS 2 (after `colcon build`)**
```bash
ros2 run fd_usb_02b10_ros2 install_udev.sh
```

**Option 2: Directly from the repository root (before building or on a Docker host)**
```bash
chmod +x scripts/install_udev.sh && ./scripts/install_udev.sh
```

Unplug and replug the camera after running the script. If the script added your user to the `video` group for the first time, log out and log back in (or reboot) for group permissions to take effect.

---

## Supported Resolutions

The table below lists the supported resolutions for the FD-USB-02B10 sensor in **Mono** (`stereo_camera:=false`) and **Stereo** (`stereo_camera:=true`) modes:

| # | Resolution | Mono | Stereo | Aspect Ratio / Notes |
| :- | :--- | :---: | :---: | :--- |
| 1 | **1920x1520** | `[x]` | `[x]` | $\sim 5:4$ (Full-height) |
| 2 | **1920x1512** | `[x]` | `[ ]` | 8px-aligned full-height |
| 3 | **1920x1080** | `[x]` | `[x]` | 16:9 (Full HD) |
| 4 | **1920x1072** | `[x]` | `[ ]` | 16px-aligned 1080p |
| 5 | **1520x1520** | `[ ]` | `[x]` | 1:1 (Square / VR180) |
| 6 | **1080x1080** | `[ ]` | `[x]` | 1:1 (Square / VR180) |
| 7 | **1280x720** | `[x]` | `[x]` | 16:9 (HD) |
| 8 | **1280x712** | `[x]` | `[ ]` | 8px-aligned 720p |
| 9 | **640x480** | `[x]` | `[x]` | 4:3 (VGA) |
| 10 | **640x472** | `[x]` | `[ ]` | 8px-aligned VGA |

> **Supported Frame Rates:**
> * **High-Resolution Stereo (`1920x1520`, `1520x1520`, `1920x1080`, `1080x1080` per eye):** Supports `30`, `25`, `20`, `15`, `10`, `5`, `3`, and `1` FPS.
> * **All Other Modes (`1280x720` / `640x480` stereo and all mono resolutions):** Fixed at `30` FPS in camera firmware.

> **Note on Stereo and Mono Compatibility:** Resolutions that are not compatible with stereo or mono mode will **overwrite** `stereo_camera` parameter.

---

## Usage

### Run with Default Parameters (`1280x720` Stereo @ 30 FPS)
```bash
ros2 run fd_usb_02b10_ros2 fd_usb_02b10_ros2
```

### Run with Custom Startup Parameters
```bash
ros2 run fd_usb_02b10_ros2 fd_usb_02b10_ros2 --ros-args \
  -p camera_resolution:=3 \
  -p camera_fps:=30 \
  -p stereo_camera:=false \
  -p auto_exposure:=false \
  -p manual_exposure_unit:=166 \
  -p camera_flip:=true \
  -p reliable_qos:=true
```

### Modify Parameters at Runtime
You can update any parameter while the node is running:

```bash
# Switch to manual exposure (10.0 ms shutter time)
ros2 param set /fd_usb_02b10_pub auto_exposure false
ros2 param set /fd_usb_02b10_pub manual_exposure_unit 100

# Flip the image 180 degrees immediately (no stream interruption)
ros2 param set /fd_usb_02b10_pub camera_flip true
```

Or adjust parameters interactively using `rqt_reconfigure`:
```bash
ros2 run rqt_reconfigure rqt_reconfigure
```

### Modify Multiple Parameters Simultaneously
#### YAML File (`ros2 param load`)
Save a parameter preset to a `.yaml` file and load it into `/fd_usb_02b10_pub` *(in ROS 2 Jazzy, pass a regular file path rather than `<(...)` process substitution)*:

```bash
cat << 'EOF' > /tmp/fd_cam_preset.yaml
/fd_usb_02b10_pub:
  ros__parameters:
    camera_resolution: 3
    camera_fps: 30
    stereo_camera: false
    auto_exposure: false
    manual_exposure_unit: 166
    camera_flip: true
EOF

ros2 param load /fd_usb_02b10_pub /tmp/fd_cam_preset.yaml
```

> **Note:** `ros2 param load` applies parameters sequentially one by one. If a later parameter in the file fails validation, earlier valid parameters in that file will still remain applied.

#### Single Atomic Transaction (`set_parameters_atomically`)
To validate all parameters together (all-or-nothing rollback) and trigger only **one** camera re-initialization, call the `set_parameters_atomically` service (`type`: `1` = bool, `2` = integer, `4` = string):

```bash
ros2 service call /fd_usb_02b10_pub/set_parameters_atomically rcl_interfaces/srv/SetParametersAtomically "{
  parameters: [
    {name: 'camera_resolution', value: {type: 2, integer_value: 3}},
    {name: 'camera_fps', value: {type: 2, integer_value: 30}},
    {name: 'stereo_camera', value: {type: 1, bool_value: false}},
    {name: 'auto_exposure', value: {type: 1, bool_value: false}},
    {name: 'manual_exposure_unit', value: {type: 2, integer_value: 166}},
    {name: 'camera_flip', value: {type: 1, bool_value: true}}
  ]
}"
```

---

## ROS 2 Parameters

| Parameter | Type | Default | Runtime Behavior | Description |
| :--- | :--- | :--- | :--- | :--- |
| `camera_path` | `string` | `"/dev/fd-usb-02b10"` | Re-initializes camera | V4L2 device path or udev symlink (e.g., `/dev/video0`). |
| `camera_resolution` | `int` | `7` | Re-initializes camera | Camera resolution selection (default: 1280x720) `Range: 1 - 10` |
| `camera_fps` | `int` | `30` | Re-initializes camera | Requested capture frame rate in frames per second. `Range: 1 - 30` |
| `stereo_camera` | `bool` | `true` | Re-initializes camera | `true` for side-by-side stereo splitting; `false` for mono mode. |
| `auto_exposure` | `bool` | `true` | Re-initializes camera | `true` for V4L2 aperture-priority auto exposure; `false` for manual exposure. |
| `manual_exposure_unit` | `int` | `333` | Re-initializes camera | Manual exposure time in units of $10^{-4}\text{ s}$ (used when `auto_exposure` is `false`). `Range: 3 - 2047` |
| `camera_flip` | `bool` | `false` | Immediate (no re-init) | Rotates output frames $180^\circ$ for inverted camera mounts. |
| `reliable_qos` | `bool` | `false` | Set at startup only | Use Reliable QoS instead of Best Effort (SensorDataQoS). |

### Understanding `manual_exposure_unit`

When `auto_exposure` is set to `false`, the driver configures V4L2 manual exposure (`CAP_PROP_AUTO_EXPOSURE = 1`) using `manual_exposure_unit`. Following the V4L2 absolute exposure specification (`V4L2_CID_EXPOSURE_ABSOLUTE`), **1 unit equals $10^{-4}\text{ seconds}$ ($0.1\text{ ms}$ or $100\ \mu\text{s}$)**:

$$t_{\text{exposure}} = N_{\text{exp}} \times 10^{-4}\text{ s} = \frac{N_{\text{exp}}}{10}\text{ ms}$$

where $N_{\text{exp}}$ is `manual_exposure_unit`.

| `manual_exposure_unit` | Exposure Time | Equivalent Shutter Speed | Typical Use Case |
| :--- | :--- | :--- | :--- |
| **`333`** *(default)* | $33.3\text{ ms}$ | $\approx 1/30\text{ s}$ | Matches the maximum frame interval at 30 FPS (brightest image at 30 FPS). |
| **`166`** | $16.6\text{ ms}$ | $\approx 1/60\text{ s}$ | Balanced indoor lighting / 60 FPS frame interval. |
| **`100`** | $10.0\text{ ms}$ | $1/100\text{ s}$ | Moderate motion reduction in well-lit environments. |
| **`50`** | $5.0\text{ ms}$ | $1/200\text{ s}$ | Fast-moving robotics / underwater or outdoor scenes to minimize motion blur. |

> **Tip:** Keep $t_{\text{exposure}} \le \frac{1}{\text{FPS}}$ (for example, `manual_exposure_unit <= 333` at 30 FPS). Setting an exposure time longer than the frame period forces the sensor to drop below the target frame rate.

---

## Published Topics

All image topics are published via `image_transport` using `SensorDataQoS` (`Best Effort`, `Volatile`) or `Reliable QoS` with synchronized timestamps:

| Topic | Message Type | `frame_id` | Description |
| :--- | :--- | :--- | :--- |
| `stereo_cam/left_cam/image_raw` | `sensor_msgs/msg/Image` | `left_camera` | Left eye image (`bgr8`) in stereo mode (mirrors `single_cam/image_raw` in mono mode). |
| `stereo_cam/left_cam/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `left_camera` | Compressed `JPEG` left eye image (`bgr8`) in stereo mode (mirrors `single_cam/image_raw` in mono mode). |
| `stereo_cam/right_cam/image_raw` | `sensor_msgs/msg/Image` | `right_camera` | Right eye image (`bgr8`) in stereo mode (mirrors `single_cam/image_raw` in mono mode). |
| `stereo_cam/right_cam/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `right_camera` | Compressed `JPEG` right eye image (`bgr8`) in stereo mode (mirrors `single_cam/image_raw` in mono mode). |
| `single_cam/image_raw` | `sensor_msgs/msg/Image` | `single_camera` | Full unsplit frame (`bgr8`): side-by-side stereo image or full mono frame. |
| `single_cam/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `single_camera` | Compressed `JPEG` full unsplit frame (`bgr8`): side-by-side stereo image or full mono frame. |

---
