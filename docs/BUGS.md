# Bug & Issue Report — UGV Raspberry Pi Software

This report lists defects, risky patterns, and likely-incorrect behavior found
during a code review of the repository. Each entry gives the **location**, a
**plain-language explanation**, **why it matters**, and a **suggested fix**.

Severity legend:
- 🔴 **High** — can crash, corrupt data, create a security hole, or break a feature.
- 🟠 **Medium** — wrong behavior in real situations, or works only by luck.
- 🟡 **Low** — robustness, correctness-in-edge-cases, dead code, or style that
  invites future bugs.

> Note on impact: the live website uses the MJPEG `<img src="/video_feed">` stream,
> **not** WebRTC. So although several WebRTC bugs below are genuine, they affect an
> unused code path. They are still worth fixing or deleting.

---

## 🔴 High severity

### H1. Path traversal in `/delete_photo` and `/delete_video` — arbitrary file deletion
**Where:** `app.py:170-178` (`delete_photo`), `app.py:193-201` (`delete_video`).

```python
filename = request.form.get('filename')
os.remove(os.path.join(thisPath + '/templates/pictures', filename))
```

**Problem:** The user-supplied `filename` is joined to a directory and deleted with
no validation. Because `os.path.join(base, "../../something")` escapes the base
directory, a malicious request like `filename=../../app.py` (or `../../../etc/...`)
lets anyone on the network **delete arbitrary files** the process can write to.
There is no authentication on the web app, so this is reachable by anyone who can
open the page.

**Why it matters:** Remote, unauthenticated file deletion. Could brick the install.

**Fix:** Sanitize and confine the path. For example:
```python
from werkzeug.utils import secure_filename
fn = secure_filename(filename or "")
target = os.path.join(thisPath, 'templates/pictures', fn)
# ensure the resolved path is still inside the pictures dir
base_dir = os.path.realpath(os.path.join(thisPath, 'templates/pictures'))
if not os.path.realpath(target).startswith(base_dir + os.sep):
    return jsonify(success=False)
```
The same fix applies to `delete_video` and to `play_audio` (`app.py:458-463`), which
also builds a path from raw user input.

---

### H2. WebRTC `manage_connections` references an undefined variable `pc`
**Where:** `app.py:208-216`.

```python
def manage_connections(pc_id):
    if len(active_pcs) >= MAX_CONNECTIONS:
        ...
    active_pcs[pc_id] = pc      # <-- 'pc' is not defined in this function
```

**Problem:** `pc` is neither a parameter nor a local; it is a free name that resolves
to a module global that doesn't exist. Calling this function raises
`NameError: name 'pc' is not defined`. Confirmed by static analysis (the function
uses `pc` but never receives or assigns it).

**Why it matters:** The entire `/offer` WebRTC negotiation fails. (Currently masked
because the UI uses MJPEG, but the route is still exposed.)

**Fix:** Pass the connection in: `def manage_connections(pc_id, pc):` and call
`manage_connections(pc_id, pc)` from `offer_async` (`app.py:231`).

---

### H3. WebRTC offer/answer logic is incorrect (`aiortc` misused)
**Where:** `app.py:219-248`.

```python
await pc.createOffer(offer)          # wrong: createOffer takes no args
await pc.setLocalDescription(offer)  # sets local desc to the *remote* offer
```

**Problems (multiple):**
1. The incoming SDP `offer` should be applied with `await pc.setRemoteDescription(offer)`.
2. The answer should be produced with `answer = await pc.createAnswer()` then
   `await pc.setLocalDescription(answer)`. `createOffer(offer)` is not a valid call.
3. `offer()` (`app.py:243-248`) creates a fresh event loop and then uses
   `asyncio.run_coroutine_threadsafe(...)` on a loop that is **never running** in
   another thread, then blocks on `future.result()`. Since nothing drives the loop,
   this **deadlocks** (the result never arrives). It should be
   `loop.run_until_complete(offer_async())`.

**Fix:** Rewrite per the standard aiortc pattern (setRemoteDescription → createAnswer
→ setLocalDescription) and run the coroutine with `loop.run_until_complete`. Or, since
it's unused, **delete the WebRTC code** entirely to reduce attack surface.

---

### H4. Video recording crashes for USB cameras (wrong color conversion)
**Where:** `cv_ctrl.py:284`.

```python
self.writer.append_data(np.array(cv2.cvtColor(input_frame, cv2.COLOR_BGRA2RGB)))
```

**Problem:** `COLOR_BGRA2RGB` assumes a **4-channel** (BGRA) image. The CSI camera is
configured as `XRGB8888` (4 channels) so it happens to work, but the **USB camera**
path (`cv2.VideoCapture`, `cv_ctrl.py:156`) and the OAK path produce **3-channel BGR**
frames. Calling `BGRA2RGB` on a 3-channel frame raises an OpenCV error, so the
`writer.append_data` throws and recording silently fails (the exception isn't caught
here; it propagates up and is swallowed by the outer handler, but no video is saved).

**Why it matters:** A core advertised feature (video recording) is broken on USB and
OAK cameras.

**Fix:** Convert based on channel count, e.g.:
```python
if input_frame.shape[2] == 4:
    rgb = cv2.cvtColor(input_frame, cv2.COLOR_BGRA2RGB)
else:
    rgb = cv2.cvtColor(input_frame, cv2.COLOR_BGR2RGB)
self.writer.append_data(rgb)
```

---

## 🟠 Medium severity

### M1. Recorded video plays too fast (hard-coded 30 fps)
**Where:** `cv_ctrl.py:280` — `self.writer = imageio.get_writer(video_filename, fps=30)`.

**Problem:** The writer is told the video is 30 fps, but actual processed frame rate
(`self.video_fps`) is typically far lower (vision processing, JPEG encoding, and a
single-board CPU). Frames are appended at the real (slower) rate but played back at
30 fps, so recordings are sped up and durations are wrong.

**Fix:** Use the measured FPS, or timestamp frames. At minimum set `fps` closer to the
real value, or compute it after the fact.

---

### M2. LiDAR auto-reconnect can crash inside its own error handler
**Where:** `base_ctrl.py:126-128`.

```python
except Exception as e:
    print(f"[base_ctrl.lidar_data_recv] error: {e}")
    self.lidar_ser = serial.Serial(glob.glob('/dev/ttyACM*')[0], 230400, timeout=1)
```

**Problem:** If the LiDAR was unplugged (a common cause of the original exception),
`glob.glob('/dev/ttyACM*')` returns an empty list and `[0]` raises `IndexError`. This
secondary exception is **not** caught, so it escapes `lidar_data_recv` and breaks the
`base_data_loop` thread (`app.py:548-549`), stopping all sensor/LiDAR updates.

**Fix:** Guard the reconnect:
```python
ports = glob.glob('/dev/ttyACM*')
self.lidar_ser = serial.Serial(ports[0], 230400, timeout=1) if ports else None
```

---

### M3. `feedback_data()` discards buffered data and can block the sensor loop
**Where:** `base_ctrl.py:150-166`.

**Problem:** After draining `in_waiting`, the method calls `self.rl.clear_buffer()`
(which flushes the serial input) and then `self.rl.readline()` again. `readline()`
blocks until a newline arrives. In the tight `base_data_loop` (every 25 ms,
`app.py:551`) this can stall the loop and, combined with `clear_buffer`, **throws away
telemetry** that just arrived. The control flow is also convoluted: it returns early
only for `T == 1003` inside the loop, otherwise falls through to the flush+blocking
read.

**Why it matters:** Inconsistent/dropped telemetry (battery voltage, angles) and
potential loop stalls.

**Fix:** Read available complete lines without flushing the buffer; only parse what is
actually there and return the most recent valid frame, without an extra blocking read.

---

### M4. No authentication, dev server bound to all interfaces
**Where:** `app.py:620` — `socketio.run(app, host='0.0.0.0', port=5000, allow_unsafe_werkzeug=True)`.

**Problem:** The control interface (drive the robot, delete files, upload/play audio,
run arbitrary `base -c {...}` JSON to the motor controller) is exposed on every
network interface with **no login** and using the Werkzeug **development** server
(`allow_unsafe_werkzeug=True` explicitly overrides its production guard). On a shared
network, anyone can fully control the robot.

**Why it matters:** Security/safety. Combined with H1 (file deletion) and the command
console, this is a meaningful exposure.

**Fix:** At minimum document the risk; ideally add an auth token, bind to the hotspot
interface, and run behind a proper WSGI/ASGI server. Acceptable to leave as-is for an
isolated hotspot, but it should be a conscious decision.

---

### M5. `is_raspberry_pi5()` returns `None` and can mis-detect
**Where:** `app.py:7-19`.

```python
def is_raspberry_pi5():
    with open('/proc/cpuinfo', 'r') as file:
        for line in file:
            if 'Model' in line:
                if 'Raspberry Pi 5' in line:
                    return True
                else:
                    return False
```

**Problems:**
1. If no line contains `Model`, the function returns `None` (falls off the end).
   `None` is falsy, so the code picks `/dev/serial0` — fine by luck, but implicit.
2. It returns on the **first** line containing the word "Model". On some kernels the
   relevant line is `Model\t\t: Raspberry Pi 5 ...`, which works, but the logic is
   fragile (any earlier line containing "Model" would short-circuit).
3. No error handling if `/proc/cpuinfo` is unreadable.

**Fix:** Read the whole file, search explicitly, and default `False` clearly:
```python
def is_raspberry_pi5():
    try:
        with open('/proc/cpuinfo') as fh:
            return 'Raspberry Pi 5' in fh.read()
    except OSError:
        return False
```

---

### M6. Startup race: breathing-light thread fights `cmd_on_boot`/light commands
**Where:** `app.py:21` (`breath_light(15)` thread started at import) vs.
`app.py:591` `base.lights_ctrl(255, 255)`, `app.py:616` `lights_ctrl(0,0)`, and
`cmd_on_boot()` at `app.py:617`.

**Problem:** `breath_light` runs for **15 seconds** in a background thread, repeatedly
sending `lights_ctrl` commands (`base_ctrl.py:254-263`). Meanwhile the main thread
also toggles the lights and sends boot commands. While the serial **writes** are
serialized by the command queue, the **logical** light state (`base_light_status` /
`head_light_status`) is updated from two threads simultaneously, so the final LED
state and the tracked status variables can disagree. The boot lights/commands all
happen during the same 15 s window.

**Fix:** Either wait for `breath_light` to finish before boot light commands, or don't
overlap them. Guard `base_light_status`/`head_light_status` updates.

---

### M7. `math.acos` domain error in `calculate_angle`
**Where:** `cv_ctrl.py:637-650`.

```python
angle = math.acos(dot_product / (magnitude_A * magnitude_B))
```

**Problem:** Floating-point rounding can make the ratio slightly outside `[-1, 1]`,
which makes `math.acos` raise `ValueError: math domain error`. Also, if either vector
has zero length (two coincident landmarks), this divides by zero. The exception is
caught by `cv_process` (`cv_ctrl.py:942-945`), so the whole hand-detection frame is
discarded rather than degrading gracefully.

**Fix:** Clamp and guard:
```python
denom = magnitude_A * magnitude_B
if denom == 0:
    return 0.0
ratio = max(-1.0, min(1.0, dot_product / denom))
angle = math.acos(ratio)
```

---

### M8. Overlay blending double-draws / saturates the image
**Where:** `cv_ctrl.py:233-236`.

```python
mask = self.overlay.astype(bool)
input_frame[mask] = self.overlay[mask]
cv2.addWeighted(self.overlay, 1, input_frame, 1, 0, input_frame)
```

**Problem:** The first two lines copy overlay pixels onto the frame. The third line
then **adds the overlay again** on top of that (weights 1 and 1), which saturates
(clips to 255) wherever the overlay is non-black and brightens the whole frame. The
two operations are contradictory; the result is washed-out overlays. Most likely only
one of the two approaches was intended.

**Fix:** Pick one blending strategy. For opaque overlay-on-top:
```python
mask = self.overlay.astype(bool)
input_frame[mask] = self.overlay[mask]
```
(and remove the `addWeighted`), or use a single proper alpha blend.

---

## 🟡 Low severity / robustness / cleanup

### L1. Crash-prone index access in `cmdline_ctrl`
**Where:** `app.py:267-417`, e.g. `args[1]`, `args[2]`, `int(args[1][0])`, `int(args[1][1])`.

A command with too few words (e.g. just `base`, or `p` with no argument, or `s 2`)
raises `IndexError`/`ValueError`. The web path (`handle_command`, `app.py:435-438`)
wraps this in try/except so the server survives, but `cmd_on_boot` (`app.py:581-582`)
calls `cmdline_ctrl` **without** a guard — a malformed boot command would crash
startup. Add length/format checks per subcommand.

### L2. Dead / unused code
- `pcs = set()` (`app.py:67`) is never used.
- `process_cv_info` (`app.py:127-130`) is defined but never called and `pass`-es.
- `commandline_ctrl` (`cv_ctrl.py:893-894`) just `return`s.
- `global gimbal_x, gimbal_y` (`cv_ctrl.py:444`) declared but never assigned/used.
- `global head_light_pwm` / `global head_light_pwm` in `cv_detect_color` /
  `mp_detect_hand` (`cv_ctrl.py:552`) — module-level globals used where instance
  state would be clearer.
- Duplicate `import logging` (`app.py:44-45`).

Removing these reduces confusion.

### L3. `map_value` only guards one divide-by-zero case
**Where:** `cv_ctrl.py:652-655`. It checks `original_max == 0` but the real risk is
`original_max == original_min` (denominator zero). Guard the difference instead.

### L4. Bare/blanket `except:` clauses hide real errors
Many places use bare `except:` or `except Exception` that only `print` or silently
`pass` — e.g. `cv_ctrl.py:169-170` (CSI init), `:271-272` (photo write), `:306-307`
(encode), `audio_ctrl.py:40-42`, the camera init blocks. This makes failures
invisible and hard to diagnose (e.g. H4's recording failure is swallowed). Prefer
catching specific exceptions and logging with context.

### L5. `read_sensor_data` line-slicing assumptions
**Where:** `base_ctrl.py:71-76`. It slices `[:-2]` assuming every line ends in
`\r\n`, and splits at a fixed `sensor_data_max_len = 51`. Short lines or lines ending
in just `\n` lose a character; the fixed split is brittle. Use `.rstrip()` / proper
parsing.

### L6. `gimbal_track` uses `(timestamp).seconds` which ignores spans ≥ 1 day and is integer-truncated
**Where:** `cv_ctrl.py:427`, `:436`, `:497`, `:512`. `(a - b).seconds` returns only
the *seconds component* of a `timedelta` (0–59 plus the days field is separate), and
truncates sub-second timing. For the intended "has N seconds passed" checks use
`.total_seconds()`. Practically minor here, but technically incorrect.

### L7. `set_version` overlapping `info_update` text
**Where:** `app.py:251-264`. It calls `cvf.info_update(...)` for the main type and
again for the module type back-to-back; the messages stack/overwrite quickly. Minor
cosmetic issue on the video OSD.

### L8. Config write loses comments and reorders keys
**Where:** `app.py:412-413` — `yaml.dump(f, yaml_file)` rewrites the whole
`config.yaml` when running the `s` command. `safe_load`+`dump` drops comments and
sorts keys, making the file harder to read after first edit. Consider `ruamel.yaml`
to preserve formatting, or only persist the few changed keys.

### L9. `frame_process` USB recovery has no retry limit
**Where:** `cv_ctrl.py:198-203`. On a failed USB read it releases, sleeps 1 s, and
reopens `VideoCapture(0)` every frame. If the camera is permanently gone this loops
forever at 1 fps with repeated open attempts. Consider backoff and a failure cap.

### L10. `generate_frames` wraps only the `yield`, not frame production
**Where:** `app.py:133-141`. The `try/except` covers the `yield` but
`cvf.frame_process()` is outside it. `frame_process` has its own internal handling,
so this is mostly fine, but the structure is misleading.

### L11. Inconsistent identifier spelling
"movtion" (should be "motion") appears throughout (`cv_movtion_lock`,
`cv_detect_movition`, `cmd_movition_ctrl`, etc.). Not a bug, but the misspelling is
baked into `config.yaml` keys and the websocket protocol, so it must stay consistent
across Python **and** JavaScript — a refactor hazard worth noting.

---

## Summary table

| ID | Severity | Area | One-line summary |
|----|----------|------|------------------|
| H1 | 🔴 High | Web/security | Path traversal → arbitrary file deletion in delete_photo/video |
| H2 | 🔴 High | WebRTC | `manage_connections` uses undefined `pc` → NameError |
| H3 | 🔴 High | WebRTC | Offer/answer flow misuses aiortc and deadlocks the event loop |
| H4 | 🔴 High | Vision | Recording uses BGRA2RGB → crashes for USB/OAK cameras |
| M1 | 🟠 Med | Vision | Recorded video hard-coded 30 fps → plays too fast |
| M2 | 🟠 Med | Serial/LiDAR | Reconnect `glob(...)[0]` can IndexError and kill sensor loop |
| M3 | 🟠 Med | Serial | feedback_data flushes buffer + blocking read → drops/stalls telemetry |
| M4 | 🟠 Med | Security | No auth + dev server on 0.0.0.0 with unsafe override |
| M5 | 🟠 Med | Startup | `is_raspberry_pi5` returns None / fragile detection |
| M6 | 🟠 Med | Startup | Breathing-light thread races boot light/commands |
| M7 | 🟠 Med | Vision | `math.acos` domain / divide-by-zero in calculate_angle |
| M8 | 🟠 Med | Vision | Overlay blended twice → washed-out/saturated overlay |
| L1 | 🟡 Low | CLI | Unguarded arg indexing can crash (esp. cmd_on_boot) |
| L2 | 🟡 Low | Cleanup | Dead code / unused globals / duplicate import |
| L3 | 🟡 Low | Vision | map_value misses denominator==0 case |
| L4 | 🟡 Low | Robustness | Blanket except: hides errors |
| L5 | 🟡 Low | Serial | read_sensor_data brittle line slicing |
| L6 | 🟡 Low | Timing | `.seconds` instead of `.total_seconds()` |
| L7 | 🟡 Low | UI | set_version overlapping OSD text |
| L8 | 🟡 Low | Config | yaml.dump loses comments/order |
| L9 | 🟡 Low | Vision | USB camera reopen loop has no backoff/cap |
| L10| 🟡 Low | Style | generate_frames try/except placement misleading |
| L11| 🟡 Low | Naming | "movtion" misspelling baked into protocol |

---

*Reviewed against the repository state on the `claude/epic-edison-VFVWb` branch. The
companion document [`HOW_IT_WORKS.md`](./HOW_IT_WORKS.md) explains the intended
architecture.*
