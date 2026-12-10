# 🧬 Molecular Property Prediction Using Transformer

An AI-powered molecular property prediction platform that estimates drug solubility (LogS) from SMILES notation using a Transformer-based deep learning model.

## 📌 Project Overview

Molecular solubility is an important property in pharmaceutical research and drug discovery.

This project uses a Transformer neural network to predict the aqueous solubility of molecules based on their SMILES (Simplified Molecular Input Line Entry System) representations.

The application provides a simple web interface where users can enter molecular structures and receive predicted solubility values.

## ✨ Features

- **SMILES Input:** Accepts molecular structures as SMILES notation.
- **Molecular Tokenization:** Converts SMILES sequences into numerical representations.
- **Transformer-Based Prediction:** Uses a trained Transformer neural network for molecular property prediction.
- **Solubility Estimation:** Predicts molecular solubility (LogS).
- **Interactive Dashboard:** Displays prediction results through a Flask web application.
- **Data Visualization:** Provides graphical representation of predicted values.
- **Real-Time Inference:** Generates predictions using the trained model.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | PyTorch |
| Model Architecture | Transformer |
| Web Framework | Flask |
| Data Processing | NumPy |
| Input Representation | SMILES |
| Frontend | HTML, CSS, JavaScript |
| Visualization | Chart.js |

## 🧠 Model Architecture

The project uses a Transformer-based neural network with the following configuration:

- Embedding Dimension: 16
- Attention Heads: 2
- Transformer Encoder Layers: 2
- Maximum Sequence Length: 50
- Output Layer: Fully Connected Regression Layer

The model processes tokenized SMILES sequences and generates a continuous solubility prediction.

## 🔄 Project Workflow

1. User enters a molecule using SMILES notation.
2. The input is tokenized into individual molecular characters.
3. Tokens are converted into numerical sequences using the vocabulary mapping.
4. The encoded sequence is passed to the trained Transformer model.
5. The model predicts the normalized solubility value.
6. The prediction is converted back to the original scale using stored mean and standard deviation.
7. The Flask application displays the predicted LogS value and its visualization.

## 📂 Project Structure

```text
Molecular-Property-Prediction/
│
├── app.py
├── model (1).pth
├── vocab (1).pkl
├── stats.pkl
├── requirements.txt
├── README.md
├── .gitignore
│
└── templates/
    └── index.html
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Molecular-Property-Prediction.git
```

### 2. Navigate to the project directory

```bash
cd Molecular-Property-Prediction
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
python app.py
```

### 7. Open in your browser

```text
http://127.0.0.1:5000
```

## 🧪 Example Input

**SMILES Notation:**

```text
CCO
```

Enter the SMILES sequence in the application and click **Analyze Molecule** to generate the predicted solubility value.

## 📊 Applications

- Pharmaceutical research
- Drug discovery
- Molecular property estimation
- Computational chemistry
- Early-stage drug development research

## 🚀 Future Enhancements

- Integration of additional molecular properties.
- Improved molecular visualization.
- Support for larger molecular datasets.
- Model performance evaluation dashboard.
- Enhanced molecular analysis capabilities.


## Chech out the live demo
  https://molecularity-prediction-1.onrender.com



## 👩‍💻 Author

**NANDHINI S**

B.Tech – Artificial Intelligence and Data Science

---

*This project is developed for educational and research purposes. Predicted values should not be treated as experimentally validated pharmaceutical results.*
