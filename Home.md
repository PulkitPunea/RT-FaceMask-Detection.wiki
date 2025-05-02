🛡️ Face-Mask Real-Time Detection – Wiki
📌 Overview
This project is a desktop application built with Python that detects face masks in real-time using webcam input. It leverages YOLOv8, a powerful object detection model, and provides a modern graphical interface via CustomTkinter.

🖥️ Features
Real-time video capture from webcam

Detection of face masks using YOLOv8 (best.pt)

FPS (Frames Per Second) display for performance monitoring

Dynamic count of masks detected on screen

Start/Stop controls for camera feed and detection

Clean GUI with padded resizing for aspect ratio preservation

Icon support and PyInstaller compatibility for .exe packaging

🧰 Tech Stack
Python 3.8+

OpenCV – Real-time image processing

Ultralytics YOLOv8 – Object detection model

CustomTkinter – GUI framework

Pillow (PIL) – Image processing for tkinter

NumPy – Frame transformations

PyInstaller – Packaging to executable (optional)

🛠️ How to Run
Clone the repo:

bash
Copy
Edit
git clone https://github.com/your-username/face-mask-detection.git
cd face-mask-detection
(Optional) Create a virtual environment:

bash
Copy
Edit
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
Install requirements:

bash
Copy
Edit
pip install -r requirements.txt
Make sure your trained best.pt model is inside the data/ folder.

Run the app:

bash
Copy
Edit
python main.py
🎓 Training Your Own Model
To train your own YOLOv8 model on a custom dataset:

bash
Copy
Edit
yolo task=detect mode=train model=yolov8m.pt data=data.yaml epochs=50 imgsz=640
Make sure your dataset is annotated in YOLO format and data.yaml is correctly configured.

📦 Build to Executable
To create a Windows executable:

bash
Copy
Edit
pyinstaller --onefile --windowed --icon=data/icon.ico main.py
Ensure you are using the resource_path() function to load resources when bundled.

📁 File Structure
bash
Copy
Edit
face-mask-detection/
│
├── data/
│   ├── best.pt         # YOLOv8 model
│   └── icon.ico        # App icon
│
├── main.py             # Main application
├── requirements.txt    # Dependencies
└── README.md           # Project overview
🙌 Credits
[Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)

[CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)

OpenCV, Pillow, NumPy

📄 License
This project is licensed under the MIT License – free for personal and commercial use.