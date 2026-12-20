# OpenCV Video Player

A simple Python script that reads and displays a local video file frame-by-frame using OpenCV.

## Prerequisites

* Python 3.x
* OpenCV (`opencv-python`)

## Installation

1. Install the required OpenCV library:
   ```bash
   pip install opencv-python
   ```

2. Ensure your directory structure includes the video file at the specified path:
   ```text
   project-folder/
   ├── your_script.py
   └── Resources/
       └── passenger.mp4
   ```

## Usage

Run the script from your terminal:
```bash
python your_script.py
```

### Controls
* **Advance one frame:** Press any key (other than `q`) while the video window is active.
* **Quit:** Press `q` to close the window and exit the script.

## Notes
* Because the script uses `cv2.waitKey(0)`, it pauses indefinitely on each frame until a key is pressed. To play the video continuously, change `cv2.waitKey(0)` to `cv2.waitKey(25)` (adjusting the number to control playback speed in milliseconds).
* Adding `cap.release()` and `cv2.destroyAllWindows()` at the end of the script is recommended to cleanly free up system resources upon exit.
