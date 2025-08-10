# 🖱️ Hands-Free Computer Control

Control your computer **hands-free** using just your **eye blinks** and **hand gestures**.  
This project uses **OpenCV**, **MediaPipe**, and **PyAutoGUI** to detect blinks for clicks, track eye position for cursor movement, and capture hand motion for scrolling.  

## ✨ Features
- **Blink to Click** — Uses Eye Aspect Ratio (EAR) to detect blinks and perform mouse clicks.
- **Eye Movement Cursor** — Moves the mouse pointer according to your gaze direction.
- **Hand Gesture Scrolling** — Scroll up/down by moving your hand vertically.
- **Touchless Interaction** — Ideal for accessibility or sterile environments.

## 🛠 Tech Stack
- [OpenCV](https://opencv.org/) — Computer vision processing
- [MediaPipe](https://mediapipe.dev/) — Face Mesh & Hand Landmarks detection
- [PyAutoGUI](https://pyautogui.readthedocs.io/) — Automating mouse & scroll actions
- Python 3.x

## 📦 Installation

1. **Clone the repository**  
bash
git clone https://github.com/prince6387/hands-free-computer-control.git
cd hands-free-computer-control
2-Install dependencies
pip install opencv-python mediapipe pyautogui
3-Run the script
python hands_free_control.py

🎯 How It Works
Face Mesh Detection → Finds eye landmarks.

EAR (Eye Aspect Ratio) → Detects blinks to trigger clicks.

Cursor Control → Uses eye position to move the mouse.

Hand Tracking → Tracks fingertip movement to scroll.

PyAutoGUI → Executes clicks, moves, and scrolls.

| Action          | Gesture             |
| --------------- | ------------------- |
| **Click**       | Blink               |
| **Move Cursor** | Look in a direction |
| **Scroll Up**   | Move hand upward    |
| **Scroll Down** | Move hand downward  |

📌 Applications
Accessibility tools for physically impaired users

Touchless navigation in medical or cleanroom environments

Innovative Human-Computer Interaction experiments
