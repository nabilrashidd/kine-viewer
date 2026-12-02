# Kinesthesia pod viewer

Live Web Bluetooth viewer for the Kinesthesia shoe pod.

Open https://nabilrashidd.github.io/kine-viewer/ in Chrome or Edge on a computer, or in the
Bluefy browser on iPhone/iPad (Safari has no Web Bluetooth).

Published copy of `viewer/gait_viewer_12.html` from the pod's main repository; edit it there.

`two.html` is the two-feet viewer (left and right pods together), a copy of `viewer/two_feet.html`.

`raw.html` is the raw-recorder page (firmware raw-r1): raw acceleration, gyro and pressure per pod, live or from `.krec` files, a copy of `viewer/raw.html`.

`raw_label.html` is the video check for raw-recorder files (videos + left and right .krec + gait events), a copy of `viewer/raw_label.html`: several recordings (paired by `kine_left/right_<key>.krec`, else the header session) and videos, each video paired with one recording; signals under the video; ZUPT stride length / speed / foot height and foot pitch; video point tracking (NCC) with a heel → toe foot angle compared against the IMU.
It builds a gait and running report automatically when a recording opens: walking / running per stride (duty factor), cadence, contact / flight / step times, duty factor, double support, stride and step length, speed, pace, foot height, vertical oscillation / ratio, peak force and stiffness (spring-mass model, Morin 2005), foot strike angle and type (Altman & Davis 2012), pronation excursion and velocity, impact and braking, left/right symmetry and balance, PCI and DFA α, an activity timeline, trends, gait-cycle curves and data-quality checks; print to PDF or export JSON / CSV. It also finds the LED flash in the video by itself to line the video up, at the start and, if the LED was flashed again before stopping, at the end too (which also corrects the camera / pod clock difference); either flash alone is enough, so a video that started after the recording lines up on the end flash. A flash only counts if it goes dark again in place. A timeline under the video scrubs like a video editor (drag, wheel zoom, J/K/L shuttle) and marks where the flashes should be, and the picture itself zooms (wheel, + / −, drag to pan). Slow-motion videos (e.g. 240 fps played at 30 fps, 8-9× slower than real time) are mapped back to real time with a per-video Slow motion × factor: typed, estimated from the video and recording lengths, detected from the start and end flashes, or measured exactly from them; a real-time playback speed plays them at the filmed speed. Methods are listed in the page ("Methods and definitions").
