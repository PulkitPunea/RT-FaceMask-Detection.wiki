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
bash
Copy
Edit
git clone https://github.com/your-username/face-mask-detection.git
cd face-mask-detection
Optional: Create a virtual environment
bash
Copy
Edit
python -m venv venv
# Activate it:
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
Install dependencies
bash
Copy
Edit
pip install -r requirements.txt
Make sure your YOLOv8 model is in the data/ folder
Put best.pt in the data/ directory.

Run the application
bash
Copy
Edit
python main.py
🎓 Training Your Own Model
To train a YOLOv8 model:

bash
Copy
Edit
yolo task=detect mode=train model=yolov8m.pt data=data.yaml epochs=50 imgsz=640
Make sure:

Your dataset is in YOLO format

data.yaml is correctly configured with class names and paths

📦 Build to Executable
Using PyInstaller:

bash
Copy
Edit
pyinstaller --onefile --windowed --icon=data/icon.ico main.py
Make sure you're using resource_path() in code to handle file paths correctly when packaged.

📁 Project Structure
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
This project is licensed under the MIT License.
Free to use for personal or commercial purposes.