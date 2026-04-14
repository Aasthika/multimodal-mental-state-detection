Here is a clean, professional README for your Multimodal Personality Detection Project. You can copy-paste directly into README.md.

⸻

:::writing{variant=“standard” id=“84219”}

Multimodal Personality Trait Detection using Deep Learning

📌 Project Overview

This project predicts Human Personality Traits using Multimodal Deep Learning by combining:
	•	🎥 Video (Facial Expressions & Behavior)
	•	🔊 Audio (Voice Tone & Speech Patterns)

The model predicts 5 Personality Traits (OCEAN Model):
	•	Openness
	•	Conscientiousness
	•	Extraversion
	•	Agreeableness
	•	Neuroticism

This system uses ResNet18 + LSTM + Audio MFCC to analyze both visual and audio features for accurate personality prediction.

⸻

🎯 Complete Architecture

Video Input
     ↓
Frames Extracted (16 Frames)
     ↓
ResNet18 (Image Feature Extraction)
     ↓
LSTM (Temporal Learning)
     ↓
Audio Extraction
     ↓
MFCC Audio Features
     ↓
Combine Video + Audio Features
     ↓
Fully Connected Layer
     ↓
Sigmoid Activation
     ↓
5 Personality Traits Output


⸻

🧠 Model Components

🎥 Video Processing
	•	Extract 16 frames from video
	•	Use ResNet18 for feature extraction
	•	Use LSTM for sequence learning

🔊 Audio Processing
	•	Extract audio from video
	•	Convert audio to MFCC features
	•	Learn speech characteristics

🔗 Multimodal Fusion
	•	Combine video + audio features
	•	Pass through fully connected layer
	•	Output 5 personality traits

⸻

📊 Output Personality Traits (OCEAN)

Trait	Meaning
Openness	Creativity & imagination
Conscientiousness	Discipline & responsibility
Extraversion	Social & energetic behavior
Agreeableness	Kindness & cooperation
Neuroticism	Emotional stability


⸻

📁 Project Structure

DL_FINAL_PUSH_PROJECT/
│
├── app/
│   └── streamlit_app.py
│
├── dataset/
│
├── frames/
│
├── src/
│   ├── dataset.py
│   ├── extract_audio_all.py
│   ├── extract_audio_features_all.py
│   ├── extract_frames.py
│   ├── generate_labels.py
│   ├── model.py
│   ├── predict.py
│   ├── split_dataset.py
│   ├── train.py
│
└── requirements.txt


⸻

🚀 Features
	•	Multimodal Learning (Video + Audio)
	•	Deep Learning based Personality Prediction
	•	ResNet18 for visual features
	•	LSTM for temporal learning
	•	MFCC for audio features
	•	Streamlit Web Interface

⸻

⚙️ Installation

Clone Repository

git clone https://github.com/Aasthika/multimodal-mental-state-detection.git
cd multimodal-mental-state-detection

Install Requirements

pip install -r requirements.txt


⸻

▶️ Run Project

Train Model

python src/train.py

Predict Personality

python src/predict.py

Run Streamlit App

streamlit run app/streamlit_app.py


⸻

📦 Dataset

⚠️ Dataset is not uploaded to GitHub due to large size (GBs)

Dataset includes:
	•	Video Files
	•	Extracted Frames
	•	Audio Files
	•	Labels

⸻

🛠 Technologies Used
	•	Python
	•	PyTorch
	•	ResNet18
	•	LSTM
	•	MFCC
	•	Streamlit
	•	OpenCV
	•	Librosa

⸻

⭐ Project Goal

Build an intelligent system that predicts personality traits using multimodal deep learning for applications like:
	•	Interview Screening
	•	Personality Analysis
	•	Behavioral Analysis
	•	AI Psychology Systems

⸻

:::

⸻
