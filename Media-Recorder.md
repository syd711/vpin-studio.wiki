With VPin Studio you can record the screens of your frontend (PinUP Popper, PinballX, PinballY, …) as table videos.
There are two ways to record:

- the **Media Recorder** view records many tables in one go, see [Recording Tables](#recording-tables)
- the **in-game recorder** records the table you are playing when you press a button, see [In-Game Recorder](#in-game-recorder)

Recordings use `ffmpeg`. On cabinets with an NVIDIA GPU the hardware encoder (NVENC) is used, otherwise (or if NVENC
fails) the recording falls back to software encoding.

**Recording is CPU and GPU intensive. Close other applications to avoid stuttering.**

## Recording Tables

Open **Media Recorder** in the left navigation (`F8`). The entry is only shown when the frontend has screens that can
be recorded. Select the tables and the screens you want to record. The options of every enabled screen are saved
automatically:

| Option | Description |
|---|---|
| Record mode | **If Missing**: only record when the screen has no video yet. **Append**: add the recording as an additional video. **Overwrite**: replace all videos of the screen. |
| Duration | Length of the recording in seconds. |
| Initial delay | Seconds to wait after the table was loaded before the recording starts. |
| Frame rate / Orientation | 30 or 60 fps, rotation of the video. |
| In-game recording | Record this screen when the in-game record button is pressed. |
| Expert settings | Use your own `ffmpeg` command, see [Expert Settings](#expert-settings). |

<img src="https://raw.githubusercontent.com/syd711/vpin-studio/main/documentation/recorder/recorder.png" width="800" />

_Media Recorder Overview_

Press **Start** to open the recorder dialog. There you choose how the tables are launched:

- **Emulator Recording** (default): the tables are started directly with their emulator. For VPX you can choose the
  `.exe` and the "-Primary" parameter.
- **Frontend Recording**: the tables are launched through the frontend, using the configured emulator.

The tables are recorded one after another, all selected screens of a table in parallel. A table that does not start
within 60 seconds is skipped and reported at the end, the other tables are still recorded. A recording is only stored
if `ffmpeg` finished without error, so a broken clip never replaces an existing video.

<img src="https://raw.githubusercontent.com/syd711/vpin-studio/main/documentation/recorder/recorder-dialog.png" width="700" />

_Recorder Dialog_

While the screens are captured, their previews are paused ("Preview paused while recording"). No second recording can be started while a recording runs. **Stop Recording**
cancels the running recording; the videos of the tables recorded so far are kept.

## In-Game Recorder

Screens with **In-game recording** enabled are recorded when you press the record button while playing. The button
is mapped in the controller bindings (**Preferences → Controller setup**):

<img src="https://raw.githubusercontent.com/syd711/vpin-studio/main/documentation/preferences/controller-bindings.png" width="500" />

_Controller Bindings for Recordings_

<img src="https://raw.githubusercontent.com/syd711/vpin-studio/main/documentation/recorder/in-game-setting.png" width="500" />

_In-Game Settings_

- Duration and initial delay of the screen are applied, so the recording starts after the delay.
- The recording starts right away, even while other jobs (scans, backups, …) are running.
- In-game recordings are always added to the table's videos (an existing video doesn't prevent the recording).
- While a recording runs, the record button is ignored. The table keeps running when the recording finishes or is
  cancelled.

In the **Notifications** preferences you can enable notifications for the start and the end of in-game recordings. The
recording then waits until the start notification has disappeared, so it is not part of the video.

<img src="https://raw.githubusercontent.com/syd711/vpin-studio/main/documentation/recorder/notifications.png" width="500" />

_Recording Notification Settings_

## Expert Settings

If you have problems with the recording, e.g. stuttering or black videos, you can enter your own `ffmpeg` command for a
screen (**Expert settings → Edit command**). The command supports these placeholders:

| Placeholder | Value |
|---|---|
| `[width]`, `[height]` | Size of the screen |
| `[x]`, `[y]` | Position of the screen |
| `[duration]` | Duration of the recording in seconds |

The target file name is appended to the command. Examples from users:

- 30 FPS recording using NVENC / H.264:
  `ffmpeg.exe -y -video_size [width]x[height] -offset_x [x] -offset_y [y] -rtbufsize 150M -f gdigrab -framerate 30 -t [duration] -draw_mouse 0 -i desktop -c:v h264_nvenc -preset p4 -tune hq -rc vbr -cq 28 -b:v 5M -maxrate 7M -bufsize 7M -pix_fmt yuv420p`

In the recorder dialog, **Disable NVIDIA Hardware Encoding** always uses software encoding.

Known limitations:

- For the OpenGL version of Visual Pinball X, playfield recording is known not to work.
- On monitors with Windows scaling other than 100 %, the preview can show the wrong area. The recording itself is not
  affected.
