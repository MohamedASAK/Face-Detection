# Face Detection

This project uses MediaPipe and OpenCV to detect faces in real-time from a webcam feed.

---

## Features

- Real-time face detection using MediaPipe
- Draws bounding boxes around detected faces
- Displays "Face" label above each detected face

---

## Requirements

- Python 3.7+
- OpenCV (`opencv-python`)
- MediaPipe (`mediapipe`)

Install dependencies:

```sh
pip install opencv-python mediapipe
```

---

## Usage

Run the application:

```sh
python app.py
```

- A window will open showing the webcam feed.
- Detected faces are highlighted with green rectangles and labeled.
- Press `ESC` to exit.

---

## File Structure

```
Face-Detection/
├── app.py       # Main application code
├── README.md    # Project documentation
```
