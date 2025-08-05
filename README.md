# 🫀 rPPG Heart Rate Measurement System

A deep learning system for contactless heart rate measurement using facial video analysis and remote photoplethysmography (rPPG).

## 📋 Project Overview

This project develops a custom rPPG model using synthetic SCAMPS dataset to:
- Extract heart rate from facial videos without contact
- Achieve <5 BPM Mean Absolute Error  
- Real-time inference capability (<100ms per frame)
- Robust performance under varying conditions

## 🏗️ Architecture

- **Model**: 3D CNN with spatial-temporal attention mechanism
- **Input**: RGB video sequences (240x240 pixels, 30 FPS)  
- **Output**: PPG signal reconstruction + heart rate estimation
- **Training**: SCAMPS synthetic dataset (2,800 videos available)

## 📊 Current Progress

- ✅ Project structure and environment setup
- ✅ SCAMPS dataset exploration and loading
- ✅ PyTorch data pipeline with sliding windows
- ✅ Data preprocessing and visualization
- 🔄 Model architecture development (in progress)
- ⏳ Training pipeline implementation  
- ⏳ Performance evaluation and validation

## 🚀 Quick Start

1. **Setup Environment:**
```bash
python -m venv rppg_env
source rppg_env/bin/activate  # Linux/Mac
pip install -r requirements.txt
```
## 2. Download SCAMPS Dataset:
```bash
cd data/datasets/scamps/raw
wget https://facesyntheticspubwedata.z6.web.core.windows.net/neurips-2022/scamps_videos_example.tar.gz
tar -xzf scamps_videos_example.tar.gz
```
## 3. Explore Data:
```bash
jupyter notebook notebooks/02_scamps_exploration.ipynb
```
# 📁 Project Structure
```bash
rppg_project/
├── data/
│   ├── datasets/scamps/raw/    # SCAMPS synthetic data
│   ├── processed/              # Preprocessed data
│   └── raw/                   # Raw data storage
├── src/
│   ├── data/                  # Data loading and preprocessing
│   ├── models/                # Model architectures  
│   ├── utils/                 # Utility functions
│   └── evaluation/            # Metrics and evaluation
├── notebooks/                 # Jupyter notebooks for exploration
├── experiments/               # Training experiments
├── checkpoints/              # Model checkpoints
└── results/                  # Results and visualizations
```
🎯 Performance Targets

MAE: < 5 BPM (Mean Absolute Error)
RMSE: < 7 BPM (Root Mean Square Error)
Correlation: > 0.85 (Pearson correlation)
Speed: < 100ms per frame (real-time capable)

📚 Datasets

Primary: SCAMPS (Synthetics for Camera Measurement of Physiological Signals)
Future: UBFC-rPPG, PURE for cross-dataset validation

🛠️ Technologies

Deep Learning: PyTorch 2.0+
Computer Vision: OpenCV, MediaPipe
Signal Processing: SciPy, NumPy
Visualization: Matplotlib, Seaborn

📄 License
This project is for research and educational purposes.
