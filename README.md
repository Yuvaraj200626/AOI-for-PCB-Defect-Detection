# 🔍 Automated Optical Inspection (AOI) for PCB Defect Detection

An AI-powered Automated Optical Inspection (AOI) system that uses **Computer Vision, OpenCV, and YOLO** to automatically detect and classify defects in Printed Circuit Boards (PCBs). The system aims to improve PCB quality inspection by identifying manufacturing defects through deep learning-based object detection.

## 📌 Project Overview

Printed Circuit Boards (PCBs) are essential components in electronic devices. Even minor manufacturing defects can affect the performance and reliability of electronic products.

Traditional manual inspection can be time-consuming and prone to human error. This project introduces an automated defect detection approach using YOLO-based object detection and image processing techniques to identify PCB manufacturing defects efficiently.

The model achieved **94% validation accuracy** during evaluation.

## 🎯 Objectives

- Automate PCB defect detection using deep learning.
- Identify and classify manufacturing defects in PCB images.
- Apply image preprocessing techniques to improve detection performance.
- Develop a computer vision-based inspection pipeline.
- Reduce dependency on manual visual inspection.
- Improve the efficiency and consistency of PCB quality inspection.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Object Detection | YOLO |
| Deep Learning | YOLO-based detection model |
| Image Processing | OpenCV |
| Development Environment | VS Code |
| Version Control | Git, GitHub |

## 🔬 Defects Detected

The system is designed to identify PCB manufacturing defects, including:

- Missing holes
- Solder bridges
- Other PCB defects represented in the training dataset

*The actual defect categories depend on the dataset and trained model classes.*

## ⚙️ Project Methodology

The project follows a computer vision and deep learning-based workflow.

### 1. Dataset Collection
PCB images are collected and organized for model training, validation, and evaluation.

### 2. Image Annotation
Images are annotated with bounding boxes to identify defect locations and corresponding classes.

### 3. Image Preprocessing
OpenCV is used for image processing and preparation before model training and inference.

### 4. Model Training
A YOLO object detection model is trained on the annotated PCB dataset to learn defect patterns and identify manufacturing abnormalities.

### 5. Model Evaluation
The trained model is evaluated using validation data to assess its defect detection performance.

### 6. Defect Detection
The trained model processes PCB images and identifies defects by predicting their locations and classes.

## 📊 Model Performance

| Metric | Result |
|---|---|
| Model | YOLO |
| Validation Accuracy | 94% |
| Task | PCB Defect Detection |
| Approach | Object Detection |
| Framework | Python-based Computer Vision |

**Note:** The 94% figure represents the validation accuracy reported for this project. It should not be interpreted as precision, recall, or mAP unless separately measured.

## 📁 Project Structure

```text
PCB-Defect-Detection/
│
├── DATASET/
│   ├── train/
│   ├── valid/
│   ├── README.dataset.txt
│   └── README.roboflow.txt
│
├── runs/
│   └── detect/
│
├── assets/
│
├── best.pt
├── .gitattributes
├── .gitignore
├── requirements.txt
└── README.md
```

*The structure above is illustrative. Adjust it to match the actual files and folders in your repository.*

## 🚀 Installation and Setup

### Prerequisites

- Python 3.10 or later
- pip
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/Yuvaraj200626/AOI-for-PCB-Defect-Detection.git
```

### Step 2: Navigate to the Project Directory

```bash
cd AOI-for-PCB-Defect-Detection
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Project

Run the project's inference or application script using the appropriate entry point configured in the repository.

For example, if your project uses an inference script:

```bash
python predict.py
```

*Replace the example command with your actual execution script and arguments.*

## 💡 Applications

- Automated PCB manufacturing inspection
- Electronic component quality control
- Manufacturing defect identification
- Industrial computer vision systems
- AI-assisted electronics production

## 🔮 Future Enhancements

- Improve detection performance across different PCB defect categories.
- Expand the training dataset with more defect variations.
- Optimize inference speed for real-time inspection.
- Develop a graphical interface for uploading and inspecting PCB images.
- Integrate the detection system with industrial inspection workflows.
