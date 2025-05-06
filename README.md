# QASIM: Handwritten Circuit Solver

QASIM (Quality Assessment of Simulation) is a mobile app that takes a photo of a hand-drawn electrical circuit, works out the components and connections, and simulates it. Team BURAQ built it for the AI Hackathon 2025 (Bangladesh Innovation Conclave), where it won. Students often get stuck on circuit problems because they can't visualise them and desktop simulators are heavy, so QASIM turns a phone photo into node voltages in a few seconds.

Built in April–May 2025.

## How it works
1. The user photographs a circuit diagram in the Flutter app.
2. The image is cleaned up (denoising, skeletonisation, component separation).
3. A custom-trained YOLOv8 model (`YOLO_element_best.pt`) finds the components, and a second YOLO model (`YOLO_text_best.pt`) finds the text labels.
4. A CRNN model (`crnn_inference_model.h5`) reads the labels (component values).
5. Post-processing maps the wires into connections and writes a SPICE netlist.
6. NGSPICE simulates the netlist, and the node voltages are sent back to the app through a FastAPI backend.

## What's in this repo
| Folder | Contents |
|---|---|
| `APP/` | Android build (`Qasim.apk`) and a QR code to download it |
| `Code with files/` | The main pipeline notebook and the three trained models |
| `DataSet/` | Link to the public dataset used for training |
| `Report/` | Technical documentation and hackathon slides |
| `Video/` | Presentation video and an app demo |

## Tech stack
Python, Ultralytics YOLOv8, OpenCV, TensorFlow (CRNN), scikit-learn, NGSPICE / PySpice, FastAPI, Flutter.

## Team BURAQ
Built as a team for the AI Hackathon 2025. The hackathon submission repo is [Safius-Sifat/AIHackathon-Team-Buraq](https://github.com/Safius-Sifat/AIHackathon-Team-Buraq). My part was the ML pipeline and the integration.
