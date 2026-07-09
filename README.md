# Assignment 2 -- YOLOv8 Object Detection & Raspberry Pi Web Streaming

**Student:** So VanDy

## Project Overview

This project demonstrates real-time object detection using a custom
YOLOv8 model.

Two Python applications are included:

1.  **main.assignment_2.py**
    -   Runs YOLOv8 object detection using a webcam.
    -   Detects custom classes (such as `greenbox`).
    -   Draws bounding boxes and confidence scores.
    -   Displays live detection using OpenCV.
2.  **main.assignment_2_flask.py**
    -   Deploys the YOLOv8 model through a Flask web server.
    -   Captures frames from the Raspberry Pi (or USB webcam).
    -   Performs real-time inference.
    -   Streams annotated video through a web browser using MJPEG.

## Features

-   Real-time webcam detection
-   Custom YOLOv8 trained model
-   Bounding boxes with confidence scores
-   Flask web interface
-   Raspberry Pi compatible
-   ONNX model deployment support

## Project Structure

    Project/
    │── best.pt
    │── best.onnx
    │── main.assignment_2.py
    │── main.assignment_2_flask.py
    └── README.md

## Requirements

-   Python 3.10+
-   OpenCV
-   Ultralytics
-   Flask

Install dependencies:

``` bash
pip install ultralytics opencv-python flask
```

## Running the Desktop Version

``` bash
python main.assignment_2.py
```

Press **Q** to quit.

## Running the Flask Version

Update the model path if necessary:

``` python
MODEL_PATH = "best.onnx"
```

Run:

``` bash
python main.assignment_2_flask.py
```

Open a browser and visit:

    http://localhost:5000

or

    http://<raspberry-pi-ip>:5000

## Model

The project uses a custom-trained YOLOv8 model exported to: - best.pt -
best.onnx

## Output

The application detects trained objects, draws bounding boxes, displays
confidence scores, and streams the processed video in real time.

## Author

**So VanDy**
