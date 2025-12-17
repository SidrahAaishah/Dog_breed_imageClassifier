# 🐶 70 Dog Breed Classification

A **Next.js web application** that classifies **70 different dog breeds** using an **EfficientNet-B0 model** trained in PyTorch.  
The trained model is exported as **ONNX** and executed in-browser using **ONNX Runtime Web**, enabling **fast, low-latency edge inference**.

---

## 🚀 Features
- Classifies **70 dog breeds** from images  
- Model trained using **PyTorch** (EfficientNet-B0 & ResNet18)  
- Achieved **~90% validation accuracy**  
- **Runs entirely on the client side** — no backend required  
- Built with **Next.js + TailwindCSS + ONNX Runtime Web**

---

## 🧠 Machine Learning Model
- **Training Framework:** PyTorch  
- **Architectures Used:**  
  - ResNet-18  
  - EfficientNet-B0 (final model)  
- **Dataset:**  
  [Kaggle – 70 Dog Breeds Image Dataset](https://www.kaggle.com/datasets/gpiosenka/70-dog-breedsimage-data-set)  
- **Exported As:** ONNX  
- **Inference Engine:** ONNX Runtime Web  
- Training code is inside `/pytorch-training`.

---

## 🛠️ Tech Stack

### Web Application
- Next.js  
- Tailwind CSS  
- ONNX Runtime Web  
- Edge inference (browser-side)

### Machine Learning
- PyTorch  
- EfficientNet-B0  
- ONNX  

---

## 🏁 Getting Started

Install dependencies and start the development server:

```bash
npm install
npm run dev
