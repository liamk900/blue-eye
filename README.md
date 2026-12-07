# GitHub Blue Eye

An ice-blue iris follows your cursor across a field of silver glyphs. The pupil shifts as the eye moves, and bands of blue interference cut through the image. Rendered in real time with Python, NumPy, and OpenCV.

**[Launch the interactive browser demo →](https://liamk900.github.io/blue-eye/)**

Move your pointer or drag to guide the eye. Click or tap to blink. The demo also has glitch and pause controls.

[![Blue Eye looking around and blinking, with the noah.tech signature in the upper right](assets/blue-eye.gif)](https://liamk900.github.io/blue-eye/)

## Run locally

Use Python 3.10 or later on a desktop with a graphical display. From the project folder, run the commands for your system.

**Windows · PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe github_blue_eye.py
```

**macOS or Linux**

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python github_blue_eye.py
```

In VS Code, open this folder with the Python extension installed. After setup, choose `.venv` under **Python: Select Interpreter**. Press **Ctrl+Shift+B** to run or **F5** to debug.

## Controls

| Input | Action |
| --- | --- |
| Move the mouse | Guide the gaze. When the pointer rests, the eye begins to wander. |
| Left click | Blink in live mode |
| G | Trigger a glitch burst |
| R | Switch between live control and the recorded 15.2-second gaze pattern |
| Space | Pause or resume |
| Esc or Q | Close the window |
