![PlantDocBot Hero](assets/hero.png)

# 🌿 PlantDocBot – AI-Powered Plant Disease Diagnosis

**PlantDocBot** is a premium, high-performance web application designed to help farmers, gardeners, and plant enthusiasts diagnose plant diseases with precision. Leveraging state-of-the-art Deep Learning (ResNet50) and an intelligent chatbot interface, the system provides instant diagnosis and actionable treatment recommendations.

---

## ✨ Key Features

- **📷 Visual Diagnosis**: Upload a high-resolution image of a plant leaf for instant disease identification.
- **💬 AI Chatbot Integration**: Describe plant symptoms in natural language to get a diagnostic second opinion.
- **💊 Treatment Recommendations**: Automatically receive tailored suggestions and cures for identified diseases.
- **🚀 Real-time Processing**: Fast and efficient inference using optimized PyTorch models.
- **🎨 Premium UI/UX**: A clean, responsive interface built with Streamlit, focusing on user accessibility and visual clarity.

---

## 🛠️ Technology Stack

- **Frontend**: [Streamlit](https://streamlit.io/)
- **Deep Learning**: [PyTorch](https://pytorch.org/), [Torchvision](https://pytorch.org/vision/stable/index.html)
- **Model Architecture**: ResNet50 (Fine-tuned for 15 disease classes)
- **Language**: Python 3.x

---

## 🚀 Getting Started

### Prerequisites

Ensure you have Python 3.8+ installed. It is highly recommended to use a virtual environment.

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/PlantDocBot.git
   cd PlantDocBot
   ```

2. **Set up a Virtual Environment**:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

### Running the App

Launch the Streamlit dashboard:
```bash
streamlit run app.py
```

---

## 📂 Project Structure

```text
PlantDocBot/
├── app.py              # Main Streamlit application
├── backend/            
│   ├── chatbot.py      # Symptom-based diagnosis logic
│   └── treatments.py   # Disease treatment database
├── models/             
│   └── plant_disease_resnet50.pth  # Pre-trained ResNet50 model
├── assets/             # Images and branding assets
└── README.md           # Documentation
```

---

## 🧪 Supported Disease Classes

The model is currently trained to detect 15 distinct classes, including:
- **Apple**: Scab, Black Rot, Cedar Rust
- **Corn**: Gray Leaf Spot, Common Rust, Healthy
- **Grape**: Black Rot, Esca, Healthy
- **Potato**: Early Blight, Late Blight, Healthy
- **Tomato**: Early Blight, Late Blight, Healthy

---

## 🤝 Contribution Guidelines

We welcome contributions!
- Create a new branch for each feature.
- Follow the PEP 8 style guide.
- Submit a pull request with a detailed description of changes.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

Developed with ❤️ by the **PlantDocBot Team**.
