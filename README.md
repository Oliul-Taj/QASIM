# QASIM: Handwritten Circuit Solver

![AI Hackathon 2025](https://img.shields.io/badge/AI%20Hackathon%202025-Winner-0a66c2)
![YOLOv8](https://img.shields.io/badge/Detection-YOLOv8-111F68)
![TensorFlow](https://img.shields.io/badge/OCR-TensorFlow%20CRNN-FF6F00?logo=tensorflow&logoColor=white)
![NGSPICE](https://img.shields.io/badge/Simulation-NGSPICE-2e7d32)
![Flutter](https://img.shields.io/badge/Mobile-Flutter-02569B?logo=flutter&logoColor=white)

QASIM (Quality Assessment of Simulation) is a mobile app that takes a photo of a hand-drawn electrical circuit, identifies the components and connections, and simulates it to return node voltages. Team BURAQ built it for the AI Hackathon 2025 (Bangladesh Innovation Conclave), where it won.

Built in April–May 2025.

<p align="center">
  <img src="assets/logo.jpeg" width="220" alt="QASIM logo">
</p>

## The problem
Students learning circuit analysis often get stuck verifying hand-drawn schematics, while desktop circuit simulators are slow to set up for quick checks. QASIM turns a phone photo of a hand-drawn circuit into simulated node voltages in seconds.

## How it works
1. The user photographs a hand-drawn circuit diagram in the Flutter app.
2. OpenCV cleans up the image (denoising, skeletonisation, and component separation).
3. A custom-trained YOLOv8 model (`ml/models/YOLO_element_best.pt`) detects electrical components, and a second YOLO model (`ml/models/YOLO_text_best.pt`) locates text labels.
4. A CRNN model (`ml/models/crnn_inference_model.h5`) reads the component values from the detected text regions.
5. Post-processing traces wire connectivity and generates a SPICE netlist.
6. NGSPICE simulates the netlist, and a FastAPI backend returns the node voltages to the mobile app.

## Documents and app
- **Android APK:** [`app/qasim.apk`](app/qasim.apk) (QR code: [`assets/qasim-qrcode.png`](assets/qasim-qrcode.png))
- **Pipeline notebook:** [`ml/main-pipeline.ipynb`](ml/main-pipeline.ipynb)
- **Dataset reference:** [`data/iut-dataset.txt`](data/iut-dataset.txt)
- **Documentation:** [QASIM Documentation (PDF)](docs/reports/qasim-documentation.pdf), [Seminar 1 (PDF)](docs/reports/seminar-1.pdf)
- **Slides:** [AI Hackathon slides (PDF)](docs/slides/ai-hackathon-slides.pdf), [AI Hackathon slides (PPTX)](docs/slides/ai-hackathon-slides.pptx), [Team BURAQ deck (PPTX)](docs/slides/buraq-qasim-ai-hackathon.pptx)

## Repository structure
```text
├── app/                         # Android build (qasim.apk)
├── assets/                      # Logo and APK download QR codes
├── data/                        # Dataset reference link (IUT dataset)
├── docs/
│   ├── reports/                 # Technical documentation and seminar PDF
│   └── slides/                  # Hackathon presentation decks (PDF, PPTX)
├── ml/
│   ├── main-pipeline.ipynb      # End-to-end detection, OCR and netlist pipeline
│   └── models/                  # Trained YOLOv8 (.pt) and CRNN (.h5) weights
├── Video/                       # Hackathon presentation and app demo clips
└── README.md
```

## Tech stack
Python, Ultralytics YOLOv8, OpenCV, TensorFlow (CRNN), scikit-learn, NGSPICE / PySpice, FastAPI, Flutter.

## Team BURAQ
Built as a team for the AI Hackathon 2025. The hackathon submission repo is [Safius-Sifat/AIHackathon-Team-Buraq](https://github.com/Safius-Sifat/AIHackathon-Team-Buraq).
