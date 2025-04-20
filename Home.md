# 🎯 Taherkhani Dual Attention DTI Model

Welcome to the official Wiki of the **Dual Attention CNN-GNN DTI Model**, an AI-driven framework for predicting drug–target interactions with advanced attention mechanisms, pre-trained encoders, and biological context integration.

---

## 🔬 What is this Project?

This project introduces a novel **Dual Attention architecture** combining:
- A **Graph Neural Network (GNN)** for chemical compounds (SMILES)
- A **Convolutional Neural Network (CNN)** for protein sequences
- **Cross-modal dual attention** mechanism for fusion
- Pre-training with **ProtBERT** and **GROVER**
- **Context-awareness** using tissue-specific gene expression
- **Knowledge graph embeddings** for enhanced biological insight

---

## 📁 Project Contents

| File/Folder | Description |
|-------------|-------------|
| `dual_attention_dti_model.py` | Complete PyTorch implementation of the model |
| `article/data/davis/` | Preprocessed Davis benchmark dataset |
| `Dual_Attention_CNN-GNN_DTI_Model_Shayan_Taherkhani.pdf` | Full academic paper detailing architecture, experiments, and results |
| `header (2).png` | Banner image used in the repository and README |

---

## 📈 Main Results (Davis Dataset)

| Metric       | Score |
|--------------|-------|
| MSE          | **0.19** |
| CI           | **0.875** |
| RMSE         | **~0.43** |
| Cold-start CI| **0.75** (avg) |

---

## 🧪 Key Features

- Full PyTorch-based implementation using **GATConv**, **1D CNNs**, and **attention fusion**
- Flexible integration of **knowledge graphs** and **expression data**
- Extensive evaluation on both **random split** and **cold-start scenarios**
- Interactive **visualizations**, training curves, attention heatmaps
- Ideal for further research, drug discovery pipelines, and benchmark studies

---

## 📄 Official Paper

📘 **[Dual_Attention_CNN-GNN_DTI_Model_Shayan_Taherkhani.pdf](https://github.com/Shayanthn/Taherkhani-DualAttention-DTI/blob/main/Dual_Attention_CNN-GNN_DTI_Model_Shayan_Taherkhani.pdf)**

Read the full methodology, architecture, benchmarks, and future directions.

---

## 🧠 Author

**Shayan Taherkhani**  
Independent Researcher in AI and Drug Discovery  
📧 Email: shayanthn78@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/shayantaherkhani) | [GitHub](https://github.com/shayanthn)

---

## 📌 Banner

![Header Banner](https://github.com/Shayanthn/Taherkhani-DualAttention-DTI/blob/main/header%20(2).png)

---

Feel free to explore other pages in the Wiki for:
- Architecture details  
- Dataset and preprocessing pipeline  
- Training configurations  
- Visualizations and case studies  
- Deployment and usage
