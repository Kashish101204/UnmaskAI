# Unmask AI  
### Detection of AI-Generated Faces using Vision Transformers  

---

## Overview  
Unmask AI is a deep learning system designed to classify facial images as real or AI-generated.  
It uses DINOv2 Vision Transformer embeddings along with a lightweight classifier to detect subtle inconsistencies in synthetic images.

---

## Key Features  
- DINOv2 for feature extraction  
- Lightweight neural network classifier  
- Robust to variations in lighting, pose, and image quality  
- Achieves 93.42% test accuracy  

---

## Problem Statement  
With the rise of realistic AI-generated faces, distinguishing them from real images has become challenging.  
This project builds a system that extracts meaningful features and accurately classifies images under diverse conditions.

---

## Tech Stack  
- PyTorch  
- Torchvision  
- Transformers  
- Scikit-learn  
- PIL  

---

## Dataset  
- Total images: 9630  
  - Real: 5000  
  - AI-generated: 4630  
- Train-Test Split: 80-20  

### Augmentations  
- Rotation  
- Perspective distortion  
- Blur  
- Color jitter  
- Random erasing  

---

## Methodology  

### Feature Extraction  
Images are processed using a pretrained DINOv2 Vision Transformer to generate embeddings capturing texture, geometry, and global context.

### Classification  
A feed-forward neural network is trained on these embeddings to classify images as real or AI-generated.

---

## Pipeline  

Input Image -> Preprocessing -> DINOv2 Embedding -> Classifier -> Output  

---

## Results  

| Metric   | Value   |
|----------|--------|
| Accuracy | 93.42% |
| Task     | Binary Classification |

The model generalizes well and can detect highly realistic AI-generated faces.

---

## Applications  
- Identity verification systems  
- Fraud detection (banking, KYC)  
- Social media moderation  
- Digital forensics  
- Media verification  

---

## Limitations  
- Limited to facial images  
- Requires GPU for feature extraction  
- Performance may degrade with future generative models  

---

## Future Work  
- Video deepfake detection  
- Lightweight models for deployment  
- Generator identification  

---

## Setup  

### Clone Repository  
```bash
git clone https://github.com/your-username/unmask-ai.git
cd unmask-ai
