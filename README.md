---
license: mit
base_model: MCG-NJU/videomae-base
tags:
- video-classification
- crime-detection
- violence-detection
- videomae
- computer-vision
- security
- surveillance
- generated_from_trainer
language:
- en
datasets:
- jinmang2/ucf_crime
metrics:
- accuracy
- precision
- recall
- f1
pipeline_tag: video-classification
model-index:
- name: videomae-crime-detector-ultra-v1
  results:
  - task:
      name: Violence Detection
      type: video-classification
    dataset:
      name: UCF Crime Dataset (Subset)
      type: jinmang2/ucf_crime
      args: violence_detection
    metrics:
    - name: Accuracy
      type: accuracy
      value: 0.7188
    - name: Precision
      type: precision
      value: 0.7207
    - name: Recall
      type: recall
      value: 0.7188
    - name: F1
      type: f1
      value: 0.7190
---

# Videomae Crime Detector Ultra V1

This model is a fine-tuned version of [MCG-NJU/videomae-base](https://huggingface.co/MCG-NJU/videomae-base) on the UCF Crime dataset with **event-based binary classification**. It achieves the following results on the evaluation set:

- **Loss**: 1.4159
- **Accuracy**: 0.7188
- **Precision**: 0.7207
- **Recall**: 0.7188
- **F1 Score**: 0.7190

## 🎯 Model Overview

This VideoMAE model has been fine-tuned for **binary violence detection** in video content. The model classifies videos into two categories:
- **Violent Crime** (1): Videos containing violent criminal activities
- **Non-Violent Incident** (0): Videos with non-violent or normal activities

The model is based on the **VideoMAE architecture** and has been specifically trained on a curated subset of the UCF Crime dataset with event-based categorization for realistic crime detection scenarios.

## 📊 Dataset & Training

### Dataset Composition

**Total Videos**: 600
- **Violent Crime Videos**: 300
- **Non-Violent Incident Videos**: 300

**Class Balance**: 50.0% violent crimes

**Event Distribution**:
- **Abuse**: 28 videos
- **Arrest**: 18 videos
- **Arson**: 16 videos
- **Assault**: 62 videos
- **Burglary**: 120 videos
- **Explosion**: 54 videos
- **Fighting**: 48 videos
- **RoadAccidents**: 58 videos
- **Robbery**: 184 videos
- **Shoplifting**: 36 videos
- **Stealing**: 46 videos
- **Vandalism**: 72 videos

**Data Splits**:
- **Training**: 384 videos
- **Validation**: 96 videos  
- **Test**: 120 videos

## 🎯 Performance

### Performance Metrics

**Validation Performance**:
- **eval_loss**: 1.4159
- **eval_accuracy**: 0.7188
- **eval_precision**: 0.7207
- **eval_recall**: 0.7188
- **eval_f1**: 0.7190
- **eval_runtime**: 11.1870
- **eval_samples_per_second**: 8.5810
- **eval_steps_per_second**: 4.2910
- **epoch**: 15.0000

**Test Performance**:
- **eval_loss**: 1.7586
- **eval_accuracy**: 0.6833
- **eval_precision**: 0.6963
- **eval_recall**: 0.6833
- **eval_f1**: 0.6802
- **eval_runtime**: 13.9918
- **eval_samples_per_second**: 8.5760
- **eval_steps_per_second**: 4.2880
- **epoch**: 15.0000

**Training Information**:
- **Training Time**: 69.5 minutes
- **Best Accuracy Achieved**: 0.7188
- **Model Architecture**: VideoMAE Base (fine-tuned)
- **Fine-tuning Approach**: Event-based binary classification

## 🚀 Training Procedure

### Training Hyperparameters

The following hyperparameters were used during training:
- **Learning Rate**: 5e-05
- **Train Batch Size**: 2
- **Eval Batch Size**: 2 
- **Optimizer**: AdamW with betas=(0.9,0.999) and epsilon=1e-08
- **LR Scheduler Type**: Linear
- **Training Epochs**: 15
- **Weight Decay**: 0.01

### Training Results

| Training Loss | Epoch | Step | Validation Loss | Accuracy |
|---------------|-------|------|-----------------|----------|
| 0.71875 | 15.00 | N/A | 1.4159 | 0.7188 |

### Framework Versions

- **Transformers**: 4.30.2+
- **PyTorch**: 2.0.1+
- **Datasets**: Latest
- **Device**: Apple Silicon MPS / CUDA / CPU (Auto-detected)

## 🚀 Quick Start

### Installation

```bash
pip install transformers torch torchvision opencv-python pillow
```
## Run
 - python run main.py
 - python run test.py
 
## 📈 Technical Specifications

- **Base Model**: MCG-NJU/videomae-base
- **Architecture**: Vision Transformer (ViT) adapted for video
- **Input Resolution**: 224x224 pixels per frame
- **Temporal Resolution**: 16 frames per video clip
- **Output Classes**: 2 (Binary classification)
- **Training Framework**: HuggingFace Transformers
- **Optimization**: AdamW optimizer with learning rate 5e-5

## ⚠️ Limitations

1. **Dataset Scope**: Trained on a subset of UCF Crime dataset - may not generalize to all types of violence
2. **Temporal Context**: Uses 16-frame clips which may miss context in longer sequences
3. **Environmental Bias**: Performance may vary with different lighting, camera angles, and video quality
4. **False Positives**: May misclassify intense but non-violent activities (sports, action movies)
5. **Real-time Performance**: Processing time depends on hardware capabilities

## 🔒 Ethical Considerations

### Intended Use
- **Primary**: Research and development in video analysis
- **Secondary**: Security system enhancement with human oversight
- **Educational**: Computer vision and AI safety research

### Prohibited Uses
- **Surveillance without consent**: Do not use for unauthorized monitoring
- **Discriminatory profiling**: Avoid bias against specific groups or communities  
- **Automated punishment**: Never use for automated legal or disciplinary actions
- **Privacy violation**: Respect privacy laws and individual rights

### Bias and Fairness
- Model trained on specific dataset that may not represent all populations
- Regular evaluation needed for bias detection and mitigation
- Human oversight required for critical applications
- Consider demographic representation in deployment scenarios

### Future Scope

- Multimodal Fusion: Integrate audio, text (subtitles), and motion sensors with visual data for richer context    understanding.
- Real-time Edge Deployment: Optimize models for edge devices using quantization, pruning, or TensorRT acceleration to enable low-latency violence detection.
- Human-in-the-loop Systems: Create interactive dashboards where human operators can validate AI predictions and provide corrective feedback for continuous learning.
- Cross-domain Adaptation: Fine-tune model across different domains (e.g., schools, hospitals, public transport) to increase versatility and reliability.
- Integrate an automated triggering mechanism for persistent detections to notify the owner via call or message in real time.
-Developing an interactive interface to test and visualize the model’s performance, achieving seamless real-time monitoring and future scalability