# Deepfake Video Detection Using Swin3D-T and LoRA

A video-based deepfake detection system that classifies uploaded videos as **Real** or **Fake** using a fine-tuned **Swin3D-T video transformer with Low-Rank Adaptation (LoRA)**.

The system processes video frames, detects and extracts facial regions using **MTCNN**, and analyzes temporal visual patterns to identify potential facial manipulations.

The project integrates a **PyTorch-based deep learning model**, a **FastAPI backend**, and a **React dashboard** to provide video-based deepfake detection with prediction scores, inference timing, and frame-level diagnostics.

## Key Features

- **Video-Based Deepfake Detection:** Classifies videos into Real or Fake categories.
- **Swin3D-T Architecture:** Uses a 3D video transformer to learn spatial and temporal features.
- **LoRA Fine-Tuning:** Applies Low-Rank Adaptation for parameter-efficient model fine-tuning.
- **Face Detection:** Uses MTCNN to detect and extract facial regions from video frames.
- **Temporal Frame Analysis:** Samples multiple frames to analyze visual information across a video sequence.
- **Prediction Scores:** Provides Real/Fake probabilities and prediction confidence.
- **Frame-Level Diagnostics:** Displays face detection status and extracted frame information.
- **FastAPI Backend:** Handles video uploads and model inference.
- **React Dashboard:** Provides an interactive interface for video submission and prediction results.
- **CPU and CUDA Support:** Automatically selects the available inference device.

## System Architecture

The system follows a video-processing and deep learning inference pipeline.

1. **Video Upload:** The user uploads a video through the React dashboard.
2. **Video Preprocessing:** The FastAPI backend validates the uploaded video and extracts frames.
3. **Frame Sampling:** A specified number of frames are sampled from the video.
4. **Face Detection:** MTCNN detects facial regions in the extracted frames.
5. **Face Preprocessing:** Detected faces are cropped, resized, and normalized for model input.
6. **Deep Learning Inference:** The preprocessed video frames are passed to the fine-tuned Swin3D-T model.
7. **Classification:** The model generates Real/Fake prediction probabilities.
8. **Result Visualization:** The dashboard displays the prediction, confidence, inference timings, and frame-level diagnostics.

## Model and Technologies

| Component | Technology |
|---|---|
| Deep Learning Architecture | Swin3D-T |
| Fine-Tuning Technique | LoRA |
| Face Detection | MTCNN |
| Deep Learning Framework | PyTorch |
| Backend | FastAPI |
| Frontend | React |
| Video Processing | OpenCV |
| Programming Language | Python |
| API Server | Uvicorn |

### Model Configuration

The trained model configuration files are available in:

- `backend/models/swin_config.json`
- `backend/models/mtcnn_config.json`

The inference pipeline uses the shipped model checkpoint and configuration files.

## Video Processing Pipeline

The system processes uploaded videos through the following steps:

**1. Video Validation**
- Supports MP4, AVI, MOV, and MKV formats.
- Maximum file size: 100 MB.
- Maximum uploaded video duration: 5 minutes.

**2. Frame Extraction**
- Analyzes up to the first 60 seconds of the uploaded video.
- Shorter videos are analyzed in full.
- Supports frame sampling between 8 and 64 frames.
- Default frame count: 32.

**3. Face Detection and Preprocessing**
- Detects faces using MTCNN.
- Extracts facial regions from video frames.
- Resizes and normalizes face crops for model input.
- Uses the nearest successfully detected face crop as a fallback when a frame has no detected face, if an earlier or later detection is available.
- Preserves the original face detection status in frame diagnostics.

**4. Model Inference**
- Processes the preprocessed frames using the fine-tuned Swin3D-T model.
- Generates Real and Fake class probabilities.
- Calculates prediction confidence and inference timing information.

**5. Result Generation**
- Returns the predicted class (Real or Fake).
- Provides prediction probabilities and confidence.
- Reports preprocessing and model inference timings.
- Provides frame-level processing diagnostics.

## Installation and Setup

### Prerequisites

- Python 3.10 or newer
- Node.js and npm
- Git
- PyTorch-compatible CPU or CUDA environment

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_REPOSITORY_NAME>
```

### 2. Backend Setup

From the repository root, create and activate a virtual environment.

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
pip install -r backend/requirements.txt
```

Start the FastAPI server:

```bash
uvicorn main:app --app-dir backend --reload --host 0.0.0.0 --port 8000
```

Backend URLs:

- API Health Check: http://localhost:8000/
- API Documentation: http://localhost:8000/docs

### 3. Frontend Setup

Open a second terminal and navigate to the frontend directory:

```bash
cd frontend
npm install
npm run dev
```

Open the Vite development URL displayed in your terminal, usually:

http://localhost:5173

The frontend uses `http://localhost:8000` as its default backend API endpoint.

## Project Structure

```text
Deepfake-Video-Detection/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── models/
│       ├── swin_config.json
│       └── mtcnn_config.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
└── README.md
```

*Note: The structure above shows the main project components. Additional files and directories may exist in the repository.*

## Limitations and Considerations

- The system processes one video per request.
- Maximum upload size is 100 MB.
- Maximum uploaded video duration is 5 minutes.
- Only the first 60 seconds of a video are analyzed.
- Frame sampling supports 8–64 frames, with 32 as the default and trained nominal frame count.
- The system relies on visual facial information and does not currently incorporate audio-based deepfake detection.
- Prediction confidence represents the model's output score and does not guarantee that a video is authentic or manipulated.
- Detection performance depends on video quality, facial visibility, manipulation techniques, and the model's training data.
- CPU and CUDA inference are selected automatically based on PyTorch availability.

## Future Improvements

Potential future enhancements include:

- **Dataset Expansion:** Incorporating more diverse deepfake datasets, manipulation techniques, video qualities, and real-world samples to improve generalization.
- **Multimodal Deepfake Detection:** Integrating audio analysis with visual features to identify inconsistencies between speech and facial movements.
- **Explainable AI (XAI):** Introducing visual explanations such as attention maps or Grad-CAM-based visualizations to highlight suspicious facial regions and improve prediction interpretability.

## Project Objective

The primary objective of this project is to develop an automated video-based deepfake detection system that leverages spatiotemporal deep learning techniques to distinguish authentic videos from manipulated content.

The system combines video preprocessing, facial feature extraction, transformer-based deep learning, and a web-based interface to make deepfake detection more accessible and practical.
