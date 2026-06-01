# How the UGV Raspberry Pi Robot Software Works

> A plain-language tour of this repository. It assumes **zero** prior knowledge of
> Python, robots, or embedded systems. Where helpful, it points to the exact file
> and line so you can look things up yourself (for example `app.py:71` means
> *line 71 of the file `app.py`*).

---

## 1. The big picture: two computers talking to each other

This robot is actually controlled by **two separate computers** that work as a team.

1. **The "upper computer" — a Raspberry Pi.**
   This is a small but full-featured Linux computer. It is the "brain." It runs
   *all* the code in this repository. It handles the camera, the artificial-
   intelligence vision (face detection, line following, etc.), the website you use
   to drive the robot, audio, and overall decision making.

2. **The "lower computer" — an ESP32 microcontroller.**
   This is a much smaller, simpler chip buried inside the robot's base. It is the
   "muscles and reflexes." It directly drives the motors, reads the battery
   voltage, moves the camera mount (the "gimbal"/"pan-tilt"), and blinks the LEDs.
   **Its code is NOT in this repository** — it lives in a separate project
   (`ugv_base_ros` or `ugv_base_general`, mentioned in `README.md:13`).

The two computers are physically connected by a few wires called a **UART serial
link** (think of it as a private telephone line between the two chips). The
Raspberry Pi sends short text messages in **JSON** format (a simple, human-readable
way of writing data, e.g. `{"T":1,"L":0.5,"R":0.5}` meaning "drive: left motor
0.5, right motor 0.5"). The ESP32 sends sensor readings back the same way.

```mermaid
flowchart LR
    user([You: phone / laptop browser])
    subgraph pi["Raspberry Pi — the brain (THIS repo)"]
        web[Flask web server<br/>app.py]
        cv[Computer vision<br/>cv_ctrl.py]
        cam[(Camera)]
        audio[Audio / speech<br/>audio_ctrl.py]
    end
    subgraph esp["ESP32 — the muscles (separate repo)"]
        motors[Motors]
        gimbal[Pan-tilt servos]
        leds[LEDs]
        batt[Battery / sensors]
    end
    user <-->|Wi-Fi, web page| web
    web <--> cv
    cv <--> cam
    web <--> audio
    web <-->|UART serial<br/>JSON text messages| esp
    cv -->|move camera / drive| esp
```

**Why split it like this?** The ESP32 is great at doing one precise, time-critical
job forever (spinning motors at exactly the right speed). The Raspberry Pi is great
at heavy thinking (looking at camera images, running a website). Splitting the work
means each chip does what it is best at. This is a very common pattern in robotics.

---

## 2. What's in the repository

| File / folder | What it does (in one sentence) |
|---|---|
| `app.py` | The **main program** and web server — start here. |
| `base_ctrl.py` | Talks to the ESP32 over the serial wire (sends commands, reads sensors, LiDAR). |
| `cv_ctrl.py` | Everything about the **camera and computer vision** (face/color/object detection, line following, photos, video). |
| `audio_ctrl.py` | Plays sounds and does text-to-speech. |
| `os_info.py` | Reads Raspberry Pi system health (CPU temperature, RAM, Wi-Fi signal, IP address). |
| `config.yaml` | A **settings file** — numbers and names the program reads at startup so behavior can change without editing code. |
| `templates/` | The **website** (HTML, the `control.js` logic, images, fonts) shown in your browser. |
| `setup.sh` | One-time installer (run once when setting up a fresh robot). |
| `autorun.sh` | Makes the robot start this software automatically every time it powers on. |
| `start_jupyter.sh` | Starts "JupyterLab," an in-browser coding playground on port 8888. |
| `models/` | Pre-trained AI files used for face and object detection. |
| `sounds/` | Audio clips played on startup / connection. |
| `tutorial_en/`, `tutorial_cn/` | Step-by-step lessons (English / Chinese). |
| `AccessPopup/` | A helper that makes the Pi create its own Wi-Fi hotspot if no known network is found. |

---

## 3. The settings file: `config.yaml`

Before any code runs, the program reads `config.yaml`. Think of it as the robot's
**preferences menu**. Instead of hard-coding numbers everywhere, the programmers put
them in one place. Examples:

- `base_config.robot_name: UGV Rover` — the robot's display name (`config.yaml:20`).
- `base_config.main_type: 2` and `module_type: 0` — which exact robot model and
  attachment this is (`config.yaml:18-19`). `2` = UGV Rover; `0` = no extra module.
- `video.default_res_w: 640`, `default_res_h: 480` — camera picture size.
- The `code:` section (`config.yaml:33-67`) is a **dictionary of magic numbers**.
  For example `cv_face: 10303`. Whenever the website wants to say "turn on face
  detection," it sends the number `10303`. Using named codes keeps the website and
  the Python program speaking the same language.
- The `fb:` section (`config.yaml:85-100`) is the reverse: codes for **feedback**
  the robot sends back to the website (e.g. `cpu_temp: 107`).

Both the Python side and the browser side load this same file, so they always agree
on what each number means. (The browser fetches it via the `/config` web address —
see `app.py:154` and `control.js:20`.)

---

## 4. Starting up: what happens when you turn the robot on

When the robot powers on, `autorun.sh` (installed once into the Pi's "crontab," a
scheduler) launches `app.py`. Here is the startup sequence, top to bottom.

```mermaid
sequenceDiagram
    participant Boot as Pi powers on
    participant App as app.py
    participant Base as base_ctrl.py (ESP32 link)
    participant CV as cv_ctrl.py (camera)
    participant Web as Flask web server

    Boot->>App: crontab runs app.py
    App->>App: Detect Pi model, pick serial port (app.py:7-19)
    App->>Base: Open serial connection to ESP32 (app.py:17/19)
    App->>Base: Run "breathing light" animation in background (app.py:21)
    App->>App: Read config.yaml settings (app.py:26-27)
    App->>Base: Show robot name + status on OLED screen (app.py:29-32)
    App->>CV: Create camera handler, detect USB/CSI/OAK camera (app.py:70)
    App->>App: Play startup sound (app.py:594)
    App->>App: Start background threads (system info, sensor loop) (app.py:606-613)
    App->>Base: Send boot commands to ESP32 (app.py:617 / cmd_on_boot)
    App->>Web: Start website on port 5000 (app.py:620)
    Note over Web: Robot is now ready — open http://<robot-ip>:5000
```

A few highlights from this sequence:

- **Choosing the serial port (`app.py:7-19`).** Different Raspberry Pi models name
  the serial wire differently (`/dev/ttyAMA0` on a Pi 5, `/dev/serial0` on a Pi 4).
  The function `is_raspberry_pi5()` peeks at a system file (`/proc/cpuinfo`) to pick
  the right one.
- **The OLED screen** is the little display on the robot. `base.base_oled(line, text)`
  sends text to it (`base_ctrl.py:209`). The startup shows the robot name, version,
  and "Starting...".
- **`cmd_on_boot()` (`app.py:571-584`)** sends a list of setup commands to the
  ESP32: how often to report sensor data, turn serial feedback on, pick the attached
  module, and so on.
- Finally `socketio.run(app, host='0.0.0.0', port=5000, ...)` (`app.py:620`) starts
  the web server. `host='0.0.0.0'` means "accept connections from any device on the
  network," which is why you can reach it from your phone.

---

## 5. The web server (`app.py`) — the control center

`app.py` uses **Flask** (a popular Python tool for building websites) plus
**Flask-SocketIO** (for instant, two-way messaging). It does three kinds of work:

### 5a. Serving web pages and files ("routes")

A **route** is a web address the server answers. Each `@app.route(...)` line defines
one. Examples:

- `@app.route('/')` (`app.py:149`) → sends you the main control page `index.html`.
- `@app.route('/video_feed')` (`app.py:426`) → the **live video stream** (explained
  below).
- `@app.route('/get_photo_names')`, `/delete_photo`, `/get_video_names`,
  `/delete_video` (`app.py:165-201`) → manage saved photos and videos.
- `@app.route('/uploadAudio')`, `/playAudio`, `/stop_audio` (`app.py:446-468`) →
  upload and play sound files.
- `@app.route('/send_command')` (`app.py:430`) → run a typed text command (see §8).

### 5b. The live video stream

The robot shows live camera video using a simple, reliable trick called **MJPEG**:
the server sends a never-ending sequence of JPEG photos, one after another, very
fast. Your browser shows each as it arrives, so it looks like video.

```mermaid
flowchart LR
    cam[(Camera)] --> fp["cvf.frame_process()<br/>cv_ctrl.py:196"]
    fp --> gen["generate_frames()<br/>app.py:133 — yields JPEG after JPEG"]
    gen --> route["/video_feed route<br/>app.py:426"]
    route -->|"multipart/x-mixed-replace stream"| img["&lt;img src='/video_feed'&gt;<br/>index.html:86"]
```

The HTML page simply has an image tag pointing at `/video_feed` (`index.html:86`),
and `generate_frames()` (`app.py:133`) keeps pushing new JPEG frames forever.

> Note: there is also some **WebRTC** code (`/offer`, `RTCPeerConnection`) in
> `app.py:206-248`. WebRTC is a fancier, lower-latency video method, but the actual
> website does **not** use it — it uses the MJPEG `<img>` tag above. The WebRTC code
> is effectively unused (and, as the bug report notes, broken).

### 5c. Real-time two-way messaging (WebSockets)

Driving a robot needs *instant* communication — you press a key, the wheels move
*now*. Ordinary web requests are too slow and clunky for that. So the app uses
**WebSockets** (via Socket.IO), an always-open channel between browser and robot.

There are two channels ("namespaces"):

- **`/json`** (`app.py:477`): the browser sends raw JSON commands (like
  `{"T":1,"L":0.5,"R":0.5}` to drive). The server passes them straight to the ESP32.
- **`/ctrl`** (`app.py:553`): the browser sends "action codes" (the numbers from
  `config.yaml`'s `code:` section). The server looks up the matching action in a big
  table called `cmd_actions` (`app.py:72-111`) and runs it. This same channel sends
  status updates *back* to the browser (CPU temp, battery, etc.).

```mermaid
flowchart TD
    subgraph browser["Your browser (control.js)"]
        keys[You press a key / tap a button]
        joystick[On-screen joystick]
    end
    subgraph server["app.py"]
        json_ns["/json handler<br/>app.py:477"]
        ctrl_ns["/ctrl handler<br/>app.py:553"]
        actions["cmd_actions table<br/>app.py:72-111"]
    end
    keys -->|"action code, e.g. 10303"| ctrl_ns
    joystick -->|"drive JSON {T:1,L,R}"| json_ns
    ctrl_ns --> actions
    actions -->|do the thing| cvf_or_base[cv_ctrl / base_ctrl]
    json_ns --> base[base_ctrl → ESP32]
    server -. status updates .-> browser
```

**How a button press becomes an action.** When you click "Face detection" in the
browser, `control.js` sends `{"A": 10303}` over the `/ctrl` channel. The handler
`handle_socket_cmd` (`app.py:553`) reads the `A` value, finds `10303` in the
`cmd_actions` dictionary, and runs the function stored there — in this case
`lambda: cvf.set_cv_mode(...)` (`app.py:83`) which switches the camera into face-
detection mode.

---

## 6. Talking to the ESP32: `base_ctrl.py`

This file is the **translator and switchboard** between the Pi and the ESP32.

### The command queue (so messages don't collide)

Many parts of the program may want to send a command at the same moment (the driving
loop, the light animation, the camera tracker...). If they all wrote to the serial
wire simultaneously, the messages would get scrambled. To prevent that,
`BaseController` uses a **queue** (a waiting line):

- Any code that wants to send a command calls `send_command(data)`, which just drops
  the message into a queue (`base_ctrl.py:175-176`).
- A single dedicated background thread, `process_commands` (`base_ctrl.py:179-182`),
  takes messages out of the queue **one at a time** and writes them to the serial
  wire. This guarantees messages never overlap.

```mermaid
flowchart LR
    a[Driving loop] --> q
    b[Light animation] --> q
    c[Camera tracker] --> q
    q[[Command queue]] --> w["process_commands thread<br/>base_ctrl.py:179"]
    w -->|"one JSON line at a time"| esp[ESP32 over UART]
```

Helper methods wrap common commands so the rest of the code reads nicely, e.g.:
- `base_speed_ctrl(left, right)` → `{"T":1,"L":...,"R":...}` (drive) — `base_ctrl.py:194`.
- `gimbal_ctrl(x, y, spd, acc)` → move the camera mount — `base_ctrl.py:199`.
- `lights_ctrl(pwmA, pwmB)` → set LED brightness — `base_ctrl.py:237`.
- `base_oled(line, text)` → write to the little screen — `base_ctrl.py:209`.

### Reading data back

The ESP32 constantly streams sensor readings back as JSON lines. The `ReadLine`
helper class (`base_ctrl.py:16-58`) carefully reads the serial wire one complete
line at a time. `feedback_data()` (`base_ctrl.py:150-166`) parses each line into a
Python dictionary and stores the latest reading (e.g. battery voltage `v`).

### Optional extras: sensors and LiDAR

If the robot has add-ons, `ReadLine` also handles:
- An **extra sensor** board on a USB serial port (`base_ctrl.py:63-82`).
- A **LiDAR** (a spinning laser distance scanner) on another USB port
  (`base_ctrl.py:104-128`). `parse_lidar_frame` decodes the laser's binary data into
  angles and distances, which can be drawn on the video as dots (`cv_ctrl.py:339-346`).

These run in `base_data_loop()` (`app.py:535-551`), a background loop that polls the
ESP32 roughly 40 times a second.

---

## 7. The camera and AI vision: `cv_ctrl.py`

This is the largest and most interesting file. The class `OpencvFuncs` handles
everything visual. It uses **OpenCV** (a famous computer-vision library) and
**MediaPipe** (Google's library for detecting hands, faces, and body poses).

### Detecting which camera is attached

At startup it figures out which of three camera types is present (`cv_ctrl.py:150-193`):
1. **USB camera** (checked first via the `lsusb` command).
2. **CSI camera** (the official Raspberry Pi ribbon-cable camera, via `Picamera2`).
3. **OAK camera** (a smart depth camera, via `depthai`).

If none is found, it shows a gray "camera read failed" placeholder image
(`cv_ctrl.py:209-217`) instead of crashing.

### The frame loop

Every single video frame passes through `frame_process()` (`cv_ctrl.py:196`). Its
job, in order:

```mermaid
flowchart TD
    A[Grab one frame from the camera] --> B{A vision mode active?}
    B -->|Yes| C["Run detection in a side thread<br/>opencv_threading() — cv_ctrl.py:948"]
    C --> D[Blend the detection 'overlay' onto the frame]
    B -->|No| E[Maybe show on-screen info text]
    D --> F[Draw OSD: LiDAR dots / sensor text]
    E --> F
    F --> G{Photo requested?}
    G -->|Yes| H[Save JPEG to /templates/pictures]
    G --> I{Recording?}
    I -->|Yes| J[Append frame to video file]
    H --> K[Apply digital zoom if set]
    J --> K
    I --> K
    K --> L[Compress frame to JPEG]
    L --> M[Update FPS counter]
    M --> N[Return JPEG to the web stream]
```

**Why a "side thread" for detection?** AI detection (finding faces, etc.) is slow.
If the program waited for it on every frame, the video would stutter. Instead, the
heavy detection runs on a separate thread (`opencv_threading`, `cv_ctrl.py:948`)
while video keeps flowing. The detection writes its result into `self.overlay`
(a transparent layer of boxes and labels), which the main loop paints on top of the
live video. A flag called `cv_event` makes sure only one detection runs at a time.

### The vision modes

`cv_process()` (`cv_ctrl.py:931`) maps the current mode to the right function:

| Mode | Function | What it does |
|---|---|---|
| Motion | `cv_detect_movition` (`:395`) | Compares frames over time; boxes anything that moved. Can auto-snap a photo or record. |
| Face (OpenCV) | `cv_detect_faces` (`:465`) | Finds faces with a classic "Haar cascade"; can turn the head-light on when a face appears, and steer the camera to follow the biggest face. |
| Objects | `cv_detect_objects` (`:525`) | Uses a neural network (MobileNet) to label things: person, car, dog, etc. |
| Color | `cv_detect_color` (`:551`) | Finds a chosen color blob and steers the camera to keep it centered. |
| Hand (MediaPipe) | `mp_detect_hand` (`:657`) | Tracks a hand; recognizes gestures to control LEDs or take a photo. |
| Auto-drive | `cv_auto_drive` (`:747`) | **Line following** — looks at two horizontal "scan lines," finds the colored path, and steers the wheels to stay on it. |
| MediaPipe Face | `mediaPipe_faces` (`:859`) | Alternative, more modern face detector. |
| MediaPipe Pose | `mediaPipe_pose` (`:870`) | Draws a skeleton of a detected person. |

### Camera-follows-target (gimbal tracking)

Several modes can make the **camera physically turn** to keep a target centered.
`gimbal_track()` (`cv_ctrl.py:443`) computes how far the target is from the center of
the image and nudges the pan/tilt angles toward it, then sends a gimbal command to
the ESP32. This only happens when the "motion lock" is off (a safety toggle so the
camera doesn't move unexpectedly).

```mermaid
flowchart LR
    detect[Detected target position] --> err[How far from center?]
    err --> adjust["Nudge pan/tilt angles<br/>cv_ctrl.py:446-447"]
    adjust --> clamp[Keep within safe limits<br/>pan ±180°, tilt -30°..90°]
    clamp --> send["Send gimbal command to ESP32<br/>cv_ctrl.py:462"]
    send --> motor[Camera physically turns]
```

### Photos and video

- A photo is taken by setting `picture_capture_flag = True`; the next frame is saved
  as a timestamped JPEG (`cv_ctrl.py:264-272`).
- Video recording uses the `imageio` library to append frames into an `.mp4` file
  (`cv_ctrl.py:274-287`).

---

## 8. The command-line interface (`cmdline_ctrl`)

The web page has a text box where you can type commands (and the robot also sends
itself commands at boot). These are parsed by `cmdline_ctrl()` (`app.py:267-417`).
It is like a tiny language. Examples:

- `base -c {"T":1,"L":0.5,"R":0.5}` → send a raw JSON command to the ESP32 (drive).
- `audio -s hello there` → speak "hello there" out loud.
- `cv -s red` → track the color red.
- `line -s 0.7 0.8 1.6 0.0006 0.6 0.4 0.2` → tune the line-following parameters.
- `s 22` → tell the software "I am a UGV Rover (2) with no module (0)"; this rewrites
  `config.yaml` (`app.py:395-414`).
- `timelapse -s 0.1 2 5 10` → drive-and-photograph repeatedly for a time-lapse.

The web route `/send_command` (`app.py:430`) feeds whatever you type into this
parser.

---

## 9. System health and the OLED screen (`os_info.py`)

`os_info.py` runs as a background thread that periodically reads the Pi's vital
signs (`os_info.py:109-131`):
- CPU temperature (`vcgencmd measure_temp`)
- RAM usage and CPU load (via the `psutil` library)
- Wi-Fi signal strength and mode (AP/hotspot vs. STA/joined-a-network)
- The Pi's IP addresses (Ethernet and Wi-Fi)

Two loops in `app.py` use this data:
- `update_data_loop()` (`app.py:512-533`) refreshes the **OLED screen** every 5
  seconds with the IP addresses, uptime, and signal strength.
- `update_data_websocket_single()` (`app.py:486-509`) bundles all the stats and
  pushes them to the browser, where `control.js` displays them as live gauges
  (`control.js:595-722`).

---

## 10. Audio (`audio_ctrl.py`)

`audio_ctrl.py` handles sound using `pygame` (to play MP3/WAV files) and `pyttsx3`
(text-to-speech). Sounds play in background threads so they never freeze the robot.
A "play event" flag prevents two sounds from overlapping. Startup and connection
jingles live in `sounds/` and play at `app.py:594` (boot) and `app.py:151` (when a
browser connects).

---

## 11. Putting it all together: driving the robot

Here is the complete journey of a single action — **you press the "forward" key**:

```mermaid
sequenceDiagram
    participant You
    participant JS as Browser (control.js)
    participant Sock as Socket.IO /json
    participant App as app.py
    participant Q as Command queue
    participant ESP as ESP32
    participant Motor as Motors

    You->>JS: Press "W" (forward)
    JS->>JS: Build {"T":1,"L":0.3,"R":0.3} (scaled by speed)
    JS->>Sock: emit('json', data)  (control.js:754)
    Sock->>App: handle_socket_json() (app.py:477)
    App->>Q: base.base_json_ctrl(data) → queue.put (base_ctrl.py:185)
    Q->>ESP: process_commands writes JSON line (base_ctrl.py:179)
    ESP->>Motor: Spin left & right motors forward
    ESP-->>App: Streams back battery/speed feedback
    App-->>JS: Pushes status update → gauges refresh
```

Meanwhile, every 2 seconds the browser sends a **heartbeat** (`control.js:789-795`)
repeating the last drive command. This is a safety feature: if your connection drops,
the robot stops getting heartbeats and the lower computer can halt the motors.

---

## 12. How it gets installed and auto-starts

1. **`setup.sh`** (run once, with `sudo`): configures the Pi's serial port, disables
   Bluetooth (which would otherwise fight over that serial port), installs system
   packages and Python libraries into a private "virtual environment" (`ugv-env`),
   adds the user to the `dialout` group (permission to use the serial port), and
   installs audio/camera config files.
2. **`autorun.sh`** (run once): adds two scheduled jobs to the Pi's "crontab" so that
   **on every reboot** it automatically launches `app.py` (the robot) and
   `start_jupyter.sh` (the coding playground).
3. **AccessPopup**: if the Pi can't find a known Wi-Fi network, it creates its own
   hotspot so you can always connect to it directly.

```mermaid
flowchart TD
    s[Run setup.sh once] --> a[Run autorun.sh once]
    a --> r[Reboot]
    r --> cron{Crontab @reboot}
    cron --> app[Launch app.py → robot ready on :5000]
    cron --> jl[Launch JupyterLab on :8888]
```

---

## 13. Glossary for total beginners

- **Raspberry Pi** — a credit-card-sized Linux computer; the robot's brain.
- **ESP32** — a tiny, cheap microcontroller chip; the robot's reflexes/muscles.
- **UART / serial** — a simple two-wire way for two chips to exchange text.
- **JSON** — a plain-text format for data, e.g. `{"T":1,"L":0.5}`.
- **Flask** — a Python library for building websites.
- **WebSocket / Socket.IO** — an always-open, instant two-way browser↔server channel.
- **MJPEG** — "video" made of a rapid stream of JPEG photos.
- **OpenCV** — a computer-vision library (finds shapes, colors, faces in images).
- **MediaPipe** — Google's library for detecting hands, faces, and body poses.
- **Thread** — a way for a program to do several things at once.
- **Queue** — a waiting line that keeps things in order.
- **OLED** — the small text display on the robot.
- **Gimbal / pan-tilt** — the motorized mount that aims the camera.
- **LiDAR** — a spinning laser that measures distances all around the robot.
- **config.yaml** — the settings file the program reads at startup.

---

*This document describes the repository as it currently exists. For a list of
defects discovered during this review, see [`BUGS.md`](./BUGS.md).*
