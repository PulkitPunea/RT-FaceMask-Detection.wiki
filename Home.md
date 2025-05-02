
# 🛡️ Face-Mask Real-Time Detection – Wiki

## 📌 Overview
This is a Python desktop application that detects face masks in real-time using your webcam. It uses a **YOLOv8** object detection model and a sleek GUI built with **CustomTkinter**.

## 🖥️ Features
- 🎥 Real-time webcam feed  
- 🧠 Face mask detection using YOLOv8 (`best.pt`)  
- 🎛️ Start/Stop camera and detection controls  
- 📊 Live FPS counter and mask detection count  
- 🖼️ Maintains correct video aspect ratio  
- 🖱️ Responsive and modern GUI  
- 📦 Packagable as `.exe` using PyInstaller  

## 🧰 Tech Stack
- `Python 3.8+`  
- `OpenCV`  
- `Ultralytics YOLOv8`  
- `CustomTkinter`  
- `Pillow (PIL)`  
- `NumPy`  
- `PyInstaller` (for executable builds)  

## 🛠️ How to Run

### 📥 1. Clone the Repository
```bash
git clone https://github.com/your-username/face-mask-detection.git
cd face-mask-detection
```

### 🧪 2. (Optional) Create a Virtual Environment
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 🔧 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 📁 4. Add Your YOLO Model
Place your trained `best.pt` YOLOv8 model file in the `data/` directory.

### ▶️ 5. Run the App
```bash
python main.py
```

## 🎓 Train Your Own YOLOv8 Model
```bash
yolo task=detect mode=train model=yolov8m.pt data=data.yaml epochs=50 imgsz=640
```
- Annotate your dataset in YOLO format  
- Ensure `data.yaml` is correctly set up  

## 📦 Build as Executable (.exe)
Use `pyinstaller` to create a standalone app:
```bash
pyinstaller --onefile --windowed --icon=data/icon.ico main.py
```

## 📁 Project Structure
```
face-mask-detection/
│
├── data/
│   ├── best.pt         # YOLOv8 model
│   └── icon.ico        # App icon
│
├── main.py             # Application code
├── requirements.txt    # Python dependencies
└── README.md           # GitHub description
```

## 🙌 Credits
- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)  
- [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)  
- OpenCV, NumPy, Pillow  

## 📄 License
This project is licensed under the **MIT License**.  
Feel free to use, modify, and distribute it.
