
# Doctor Strange Magic Circle Filters

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-orange)](https://opencv.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand_Tracking-green)](https://developers.google.com/mediapipe)

A fun real-time **Augmented Reality (AR) filter** inspired by Doctor Strange's iconic magic circles and sigils. Using your webcam, the application tracks your hand with MediaPipe and overlays animated, rotating magic circles when you perform the signature "open hand" gesture — just like casting a spell!

Perfect as a creative coding demo, portfolio project, or starting point for gesture-based AR filters and interactive experiences.

## ✨ Features

- **Real-time hand tracking** — 21 hand landmarks detected smoothly via MediaPipe Hands
- **Gesture-activated magic shields** — Spread your fingers wide to summon rotating magic circles
- **Dual rotating overlays** — Two magic circles spin in opposite directions (clockwise + counterclockwise) for a dynamic effect
- **Dynamic sizing & positioning** — Circles scale with your hand size and follow your palm position
- **Sigil line art mode** — When hand is in a semi-open pose, glowing constellation-style lines appear across your fingertips and palm
- **Mirror effect** — Webcam feed is flipped for natural interaction
- **Lightweight & accessible** — Runs on modest hardware with just a webcam

## 🎥 How It Looks

When your hand is open wide (high finger-spread-to-palm ratio):
- Two ornate magic circles appear centered near your middle finger base
- They continuously rotate at different speeds/directions
- Semi-transparent overlay blends with the live video

When performing a medium-spread pose:
- Purple and white glowing lines connect your wrist to each fingertip and between fingers, creating a magical hand sigil

## 🛠️ Requirements

- Python 3.8 or higher
- `opencv-python`
- `mediapipe`
- A working webcam

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/philipmk42/Doctor-Strange-Magic-circle-Filters.git
cd Doctor-Strange-Magic-circle-Filters

# Navigate into the project folder
cd "Doctor Strange Filter"

# Install dependencies
pip install opencv-python mediapipe
```

> **Note:** The `magic_circles/` folder containing the PNG assets (`magic_circle_ccw.png`, `magic_circle_cw.png`, etc.) must be present in the same directory as `main.py`.

## ▶️ Usage

```bash
python main.py
```

### Controls
- **'q'** — Quit the application

### Tips for Best Results
- Use good lighting and a plain background
- Keep your hand clearly visible and facing the camera
- Spread your fingers wide and hold steady to activate the full magic circle effect
- Try different distances from the camera — the circles scale dynamically

## 🧠 How It Works (Technical Overview)

1. **Video Capture** — Opens the default webcam at 1000×780 resolution and flips the frame horizontally.
2. **Hand Detection** — MediaPipe Hands processes each frame to extract 21 3D landmarks (we use 2D pixel coordinates).
3. **Gesture Analysis**:
   - Calculates palm size (`wrist` → `index_mcp`)
   - Calculates finger spread (`index_tip` → `pinky_tip`)
   - Computes `ratio = spread / palm_size`
4. **Effect Triggering**:
   - `0.5 < ratio < 1.3` → Draws constellation lines (sigil mode)
   - `ratio > 1.3` → Activates rotating magic shield (full Doctor Strange mode)
5. **Magic Circle Rendering**:
   - Loads two RGBA magic circle images
   - Applies continuous rotation using `cv2.getRotationMatrix2D` + `cv2.warpAffine`
   - Positions and scales the circles based on hand geometry
   - Attempts alpha blending via the `transparent()` helper (see Notes below)

## 📁 Project Structure

```
Doctor-Strange-Magic-circle-Filters/
└── Doctor Strange Filter/
    ├── main.py                     # Main real-time AR application
    ├── hand_landmarks.png          # Reference diagram of MediaPipe hand landmarks
    └── magic_circles/
        ├── magic_circle_1.png
        ├── magic_circle_2.png
        ├── magic_circle_ccw.png    # Loaded for counterclockwise rotation
        └── magic_circle_cw.png     # Loaded for clockwise rotation
```

## ⚠️ Notes & Known Issues

The current `transparent()` function in `main.py` has a small bug that prevents proper alpha-channel transparency:

- It references an undefined `mask` variable (there is a commented line that hints at the original intention).
- The PNGs are loaded with `cv2.imread(..., -1)` (which preserves alpha), but the split only takes 3 channels.

### Quick Fix Suggestion

Replace the `transparent` function with this improved version for correct blending:

```python
def transparent(targetImg, x, y, size=None):
    if size is not None:
        targetImg = cv2.resize(targetImg, size)

    newFrame = img.copy()
    h, w = targetImg.shape[:2]
    roi = newFrame[y:y + h, x:x + w]

    if targetImg.shape[2] == 4:
        b, g, r, a = cv2.split(targetImg)
        overlay_color = cv2.merge((b, g, r))
        mask = a
    else:
        b, g, r = cv2.split(targetImg)
        overlay_color = cv2.merge((b, g, r))
        mask = np.ones((h, w), dtype=np.uint8) * 255

    mask = cv2.medianBlur(mask, 5)  # Optional: smooth edges
    img1_bg = cv2.bitwise_and(roi, roi, mask=cv2.bitwise_not(mask))
    img2_fg = cv2.bitwise_and(overlay_color, overlay_color, mask=mask)
    newFrame[y:y + h, x:x + w] = cv2.add(img1_bg, img2_fg)

    return newFrame
```

Don't forget to `import numpy as np` at the top.

## 🚀 Future Improvements (Ideas)

- Add more magic circle variants or particle effects
- Support for both hands simultaneously
- Voice activation or additional gestures (e.g., "snap" to dismiss)
- Record video / export GIF functionality
- GUI controls for rotation speed, size multiplier, colors
- Integration with other AR filters or games

## 👤 Author

**philipmk42** (Philip Mathew)

This project was built as a creative exploration of real-time computer vision, hand tracking, and magical AR effects.

## 📜 License

No license has been specified yet.  
This project is shared for educational and portfolio purposes. If you use or modify it, consider adding an open-source license (MIT, Apache 2.0, etc.).

## 🙏 Acknowledgments

- **MediaPipe** by Google — excellent real-time hand tracking
- **OpenCV** — the backbone of computer vision in Python
- Marvel Studios / Doctor Strange — for the visual inspiration

---

*Made with ✨ and a little bit of magic.*

If you found this project helpful or built something cool with it, feel free to star the repo or reach out!
