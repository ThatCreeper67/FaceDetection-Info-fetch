# AI EXB FaceDetect

A local face-detection and information portal application. Captures video from a webcam, OBS Virtual Camera, or compatible network stream, then shows the annotated feed in a browser dashboard.

## Features

- Real-time face detection using OpenCV's SSD DNN model
- Face recognition using a 128-dimensional ONNX embedding model and cosine similarity
- Flask dashboard with live video and face metadata delivered over WebSockets
- Camera selection at startup or from the dashboard, including OBS Virtual Camera and RTSP/HTTP sources
- Still-image analysis by upload; the upload endpoint analyzes the image without saving it
- Voice-triggered recording with offline VOSK speech recognition
- Optional CUDA rendering for face-box overlays

## Requirements

- Python 3.10 or later (use a version supported by the installed OpenCV and VOSK wheels)
- A webcam or another OpenCV-compatible video source
- The face detection and recognition models listed below

The server uses Flask on port `5000` and WebSockets on port `8765`. On Windows, install `pygrabber` and `comtypes` if you want to enumerate DirectShow devices by name:

```powershell
python -m pip install pygrabber comtypes
```

## Install

From the repository root, create and activate a virtual environment, then install the project dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

`websockets` is required by the dashboard server. `requirements.txt` includes the Flask, OpenCV, NumPy, audio, speech-recognition, and speech-to-text libraries used by the project.

The main server expects these model files under `models/`:

```text
models/
├── deploy.prototxt
├── res10_300x300_ssd_iter_140000.caffemodel
└── face_recognizer.onnx
```

## Run the dashboard

With the required model files configured, start the server:

```powershell
python server.py
```

Open `http://localhost:5000/` in a browser. The server prints a LAN URL for other devices on the same network. Allow Python through the firewall if prompted.

The dashboard displays the live feed, face boxes and recognition labels. Use **Capture & analyze** to run a fresh detection and recognition pass on the latest frame. You can also upload a still image.

### Select a camera source

The default source is camera index `0`. Choose another camera or a stream at startup with `--camera`:

```powershell
python server.py --camera 1
python server.py --camera obs
python server.py --camera "rtsp://camera-host/stream"
```

Alternatively, set `CAMERA_SOURCE`:

```powershell
$env:CAMERA_SOURCE = "obs"
python server.py
```

On Windows, `obs` tries to find OBS Virtual Camera through DirectShow. If automatic discovery is unavailable, the server falls back to index `1`; set `OBS_CAMERA_INDEX` to override that index. Start OBS's Virtual Camera before selecting it. You can also switch sources from the dashboard while the server is running.

For routing a drone camera feed through a phone, scrcpy, and OBS, see [DRONE_OBS_SETUP_GUIDE.md](./DRONE_OBS_SETUP_GUIDE.md).

### Dashboard endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/camera_sources` | GET | List available/common camera sources |
| `/api/camera_status` | GET | Read the current camera status |
| `/api/set_camera_source` | POST | Change the active camera source |
| `/api/upload_image` | POST | Detect and recognize faces in an uploaded image |
| `/api/get_registered_faces` | GET | List registered names and indexed faces |
| `/api/get_student_by_id` | POST | Look up data using an exact ID |
| `/api/register_face` | POST | Register a captured face under a name |

The video and capture channel is a WebSocket on port `8765`. These endpoints and the stream do not require authentication.

## Other entry points

### Desktop webcam window

Run face detection directly in an OpenCV window, without the web dashboard:

```powershell
python face_detect.py
```

Press `q` to exit.

### Voice-controlled recording

The separate `nlp_surveillance.py` program listens for **"wake up Alex"**, records for 20 seconds, then waits for **"report Alex"** to generate a report. It requires a microphone, `sounddevice`, `vosk`, and the VOSK model directory `vosk-model-small-en-us-0.15` at the repository root:

```powershell
python nlp_surveillance.py
```

Recordings and reports are written under `recordings/`. See [NLP_SURVEILLANCE_README.md](./NLP_SURVEILLANCE_README.md) for setup details.

### Optional CUDA overlay

The renderer can use CUDA for drawing boxes and labels when CUDA bindings and a compatible driver are available:

```powershell
python -m pip install -r requirements-cuda.txt
```

This only accelerates overlay rendering. For CUDA-accelerated face detection, OpenCV itself must also be built with CUDA DNN support. See [PREREQUISITES.md](./PREREQUISITES.md) for the Windows OpenCV build setup.

## Tests

Run the tests with:

```powershell
python -m unittest test_student_database
```

`test_obs_pipeline.py` exercises real camera devices and expects a particular OBS Virtual Camera setup, so it is intended for a machine with that hardware configuration.

## Privacy and network security

The Flask and WebSocket servers bind to all network interfaces so devices on the LAN can use the dashboard. There is no login or authorization: anyone who can reach the server may view the feed, register faces, upload images, or request a student record by ID. Do not expose the application to the public internet or an untrusted network without adding authentication and access controls.

Face embeddings, student records, camera feeds, and recordings are sensitive data. Keep real roster files and generated databases private, and do not commit them to a shared repository.
