# 🖼️ Image Processing Data Science

This project focuses on **image classification using deep learning and transfer learning** techniques. A pre-trained **MobileNetV2** model is used as the backbone for feature extraction, followed by a custom fully connected neural network for multi-class image classification.


## 🚀 Project Overview

* **Domain:** Image Processing & Data Science
* **Model Type:** Convolutional Neural Network (CNN)
* **Technique:** Transfer Learning
* **Base Model:** MobileNetV2 (pre-trained on ImageNet)
* **Framework:** TensorFlow / Keras
* **Task:** Multi-class Image Classification (8 classes)

## Results
<img width="567" height="438" alt="1" src="https://github.com/user-attachments/assets/1bf9fc7c-3853-4456-9917-d8d39b64a161" />
<img width="794" height="394" alt="2" src="https://github.com/user-attachments/assets/d8862c36-b68a-4e0e-ab5b-86c8cfd474e6" />
<img width="683" height="232" alt="3" src="https://github.com/user-attachments/assets/4953b313-8c78-4ea2-a7a3-776b5dd66f07" />


### 🔹 Custom Classification Head

* Global Average Pooling
* Fully Connected Layers:

  * Dense(256) → Dropout(0.2)
  * Dense(128) → Dropout(0.2)
  * Dense(64) → Dropout(0.2)
  * Dense(32) → Dropout(0.2)
  * Dense(16) → Dropout(0.2)
* Output Layer:

  * Dense(8, activation=`softmax`)


## 🏋️ Training Strategy

* Transfer learning with frozen base model
* Data augmentation for better generalization
* Categorical cross-entropy loss
* Optimizer: Adam
* Dropout layers to reduce overfitting



## 📊 Results

* Efficient training with fewer parameters
* Good generalization on validation data
* Lightweight and suitable for real-world deployment


## 📌 Use Cases

* Object Recognition
* Medical Image Analysis
* Autonomous Systems
* Surveillance & Security
* Smart Applications





