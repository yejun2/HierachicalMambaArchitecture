# Hierarchical Mamba Diffusion

A hierarchical Mamba-based diffusion architecture for efficient multi-scale representation learning.

---

## 🔍 Overview

This project proposes a hierarchical Mamba-based diffusion backbone  
to address structural limitations of conventional diffusion models.

In particular, we focus on improving representation efficiency while  
mitigating exposure timing bias arising from sequential scanning in Mamba.

---

## 🚨 Motivation

Existing diffusion backbones (e.g., U-Net, DiT) suffer from:

- Inefficient multi-scale representation aggregation  
- Information bottlenecks when compressing latent features  
- Limited scalability in sequence-based architectures  

Additionally, Mamba-based models introduce:

- **Exposure timing bias** due to sequential token processing  

---

## 💡 Key Idea

We propose:

- **Hierarchical Mamba architecture**
- **Anchor-aligned multi-scale representation aggregation**
- **Extended global context design (Nx1)**

to enable:

- Efficient multi-scale feature integration  
- Improved structural consistency in generation  
- Better trade-off between efficiency and representation capacity  

---

## 🧠 Method

### 1. Hierarchical Structure
- Multi-stage latent representation (e.g., 128×128 → 1×1)
- Stage-wise Mamba blocks

### 2. Anchor-aligned Aggregation
- Align features from different resolutions into a shared anchor space
- Preserve spatial information across scales

### 3. Global Context Extension
- Replace 1×1 global context with Nx1 structure
- Reduce information bottleneck

---

## 🧪 Experiments

- **Datasets**: CelebA, FFHQ  
- **Metric**: FID  

### Observations

- Improved structural coherence in generated samples  
- Better multi-scale feature utilization  
- Reduced degradation from aggressive latent compression  

---

## 📊 Results

### Qualitative Results


## Author

# Yejun Jung
# Pusan National University, VIPLab
	•	Email: yejun2@pusan.ac.kr
	•	GitHub: https://github.com/yejun2
