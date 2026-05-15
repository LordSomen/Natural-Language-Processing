# Natural Language Processing Projects

A comprehensive collection of Natural Language Processing (NLP) projects and assignments, featuring various machine learning approaches, deep learning models, and advanced NLP techniques.

## 📋 Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Projects](#projects)
- [Installation](#installation)
- [Requirements](#requirements)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## 🎯 Overview

This repository contains multiple NLP projects and coursework assignments that explore different aspects of Natural Language Processing, including:

- **Machine Learning Models**: Implementation of SVM, Neural Networks, and LSTM models for NLP tasks
- **Deep Learning**: Transformer architectures and advanced neural network approaches
- **Topic Modeling**: Latent Dirichlet Allocation (LDA) for topic discovery
- **Linear Algebra**: Singular Value Decomposition (SVD) applications in NLP
- **Advanced Techniques**: Fine-tuned models and state-of-the-art approaches

## 📁 Repository Structure

```
Natural-Language-Processing/
├── NLP-Assignment-1/                 # First NLP assignment with multiple models
│   ├── DATASET-1/                    # Dataset 1 implementations
│   │   ├── multiLogisticReg/         # Multi-class Logistic Regression
│   │   ├── multiLSTM/                # Multi-class LSTM models
│   │   └── multiNN/                  # Multi-class Neural Networks
│   ├── DATASET-2/                    # Dataset 2 implementations
│   │   ├── SVM/                      # Support Vector Machine
│   │   ├── NN/                       # Neural Network models
│   │   └── LSTM/                     # LSTM models
│   └── requirements.txt              # Python dependencies
│
├── Assignment-2/                     # Second NLP assignment
│   ├── NLP_A2/                       # Main assignment folder
│   │   ├── assignment_3_ai_tutors_dataset.json  # AI tutors dataset
│   │   ├── NLP_A2_CS24MTECH15001_CS24MTECH15013.ipynb  # Main notebook
│   │   ├── option 1.ipynb            # Alternative approach 1
│   │   ├── option 2.ipynb            # Alternative approach 2
│   │   └── Updated_finetuned_models/ # Fine-tuned model implementations
│   └── assignment.ipynb              # Assignment overview
│
├── lda/                              # Topic Modeling Project
│   ├── lda_modeling.ipynb            # LDA implementation and analysis
│   └── people_wiki.csv               # Wikipedia corpus for LDA
│
├── NB_Transformer_wex.ipynb          # Transformer architecture exploration
├── svd.md                            # Singular Value Decomposition documentation
└── LICENSE                           # Repository license

```

## 📚 Projects

### 1. NLP Assignment 1: Multi-Model Comparison

A comprehensive assignment exploring different machine learning and deep learning approaches for NLP tasks across two datasets.

**Key Features:**
- **Dataset 1**: Logistic Regression, LSTM, and Neural Network implementations
- **Dataset 2**: SVM, Neural Network, and LSTM models
- Multiple notebook formats (HTML and Jupyter notebooks)
- Comparative analysis of different architectures

**Location**: [NLP-Assignment-1/](NLP-Assignment-1/)

### 2. NLP Assignment 2: AI Tutors Dataset Analysis

Advanced assignment working with AI tutors datasets and fine-tuned language models.

**Key Features:**
- AI tutors dataset in JSON format
- Multiple implementation approaches (Option 1 & 2)
- Updated fine-tuned models for better performance
- Advanced preprocessing and feature engineering

**Location**: [Assignment-2/](Assignment-2/)

### 3. Latent Dirichlet Allocation (LDA) Modeling

Topic modeling project using LDA to discover themes in text corpora.

**Key Features:**
- Complete LDA implementation
- Wikipedia corpus analysis
- Topic discovery and visualization
- Document-topic distribution analysis

**Location**: [lda/](lda/)

### 4. Transformer Architecture Exploration

Notebook exploring the Transformer architecture, a foundational model in modern NLP.

**Key Features:**
- Deep dive into transformer mechanisms
- Self-attention mechanisms
- Practical implementation insights

**Location**: [NB_Transformer_wex.ipynb](NB_Transformer_wex.ipynb)

### 5. Linear Algebra for NLP: SVD

Mathematical foundations and applications of Singular Value Decomposition in NLP.

**Key Features:**
- Step-by-step SVD computation
- Eigenvalue and eigenvector analysis
- Applications in dimensionality reduction

**Location**: [svd.md](svd.md)

## 🛠️ Installation

### Prerequisites

- Python 3.7 or higher
- Conda (recommended) or pip
- Jupyter Notebook

### Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Natural-Language-Processing
   ```

2. **Create a conda environment** (recommended)
   ```bash
   conda create --name nlp-env --file NLP-Assignment-1/requirements.txt
   conda activate nlp-env
   ```

   Or create a new environment with Python 3.10:
   ```bash
   conda create --name nlp-env python=3.10
   conda activate nlp-env
   pip install -r NLP-Assignment-1/requirements.txt
   ```

3. **Install Jupyter** (if not already installed)
   ```bash
   conda install jupyter notebook
   ```

## 📦 Requirements

The projects use the following key libraries:

- **Deep Learning**: TensorFlow, Keras, PyTorch
- **NLP**: NLTK, SpaCy, Transformers
- **Machine Learning**: Scikit-learn, XGBoost
- **Data Processing**: Pandas, NumPy, Scipy
- **Visualization**: Matplotlib, Seaborn, Plotly
- **Synthetic Data**: Copulas, CTGAN, DeepEcho
- **Data Generation**: Faker

See [NLP-Assignment-1/requirements.txt](NLP-Assignment-1/requirements.txt) for the complete list of dependencies.

## 🚀 Usage

### Running Jupyter Notebooks

1. Activate the conda environment:
   ```bash
   conda activate nlp-env
   ```

2. Start Jupyter:
   ```bash
   jupyter notebook
   ```

3. Navigate to the desired notebook and open it

### Running Specific Projects

**NLP Assignment 1:**
```bash
cd NLP-Assignment-1/DATASET-1
jupyter notebook multiLSTM.ipynb
```

**LDA Modeling:**
```bash
cd lda
jupyter notebook lda_modeling.ipynb
```

**Assignment 2:**
```bash
cd Assignment-2/NLP_A2
jupyter notebook NLP_A2_CS24MTECH15001_CS24MTECH15013.ipynb
```

## 🤝 Contributing

Contributions are welcome! Please feel free to:

- Report issues or bugs
- Suggest improvements
- Add new NLP projects or techniques
- Enhance documentation

## 📄 License

This project is licensed under the terms specified in the [LICENSE](LICENSE) file.

## 👤 Author

**Soumyajit Pal**  
📧 cs24mtech15013@iith.ac.in

---

For any questions or issues, please feel free to reach out to the author.

## 🔗 Quick Links

- [NLP Assignment 1](NLP-Assignment-1/)
- [NLP Assignment 2](Assignment-2/NLP_A2/)
- [LDA Modeling](lda/)
- [SVD Documentation](svd.md)

---

**Last Updated**: May 2026
