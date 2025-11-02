
# Variant-X: DNA Variant Analysis Platform

**Developed by: Mayank Saraswal**

## Overview

This sophisticated web application leverages the state-of-the-art Evo2 large language model to classify how likely specific mutations in DNA are to cause diseases (variant effect prediction). The platform uses cutting-edge AI to predict the pathogenicity of single nucleotide variants (SNVs) with high accuracy and provides an intuitive interface for genetic analysis.

### What This Platform Does:
- **AI-Powered Genetic Analysis**: Uses the Evo2 model deployed on H100 GPU via Modal for high-performance variant prediction
- **Real-time Pathogenicity Assessment**: Analyzes DNA mutations to determine if they're likely pathogenic (disease-causing) or benign
- **Genomic Data Integration**: Seamlessly integrates with UCSC Genome Browser and ClinVar databases for comprehensive analysis
- **Interactive Genome Exploration**: Browse genome assemblies, chromosomes, and search for specific genes like BRCA1
- **Comparative Analysis**: Compare AI predictions against existing ClinVar classifications to validate results

### Technical Implementation by Mayank:
- **Backend**: Python with FastAPI deployed on Modal's serverless H100 GPU infrastructure
- **Frontend**: Next.js with React, TypeScript, Tailwind CSS, and Shadcn UI
- **AI Model**: Evo2 large language model for genomic sequence analysis
- **APIs**: Integration with UCSC Genome API and NCBI ClinVar/E-utilities
- **Architecture**: Full-stack application with real-time variant analysis capabilities

TL;DR / Simpler Version\
DNA is like a long code made of A, T, G, and C. Small changes (mutations) in specific parts of this code, like in genes responsible for preventing cancer, can increase a person's risk of developing the disease. For instance, if an 'A' appears where a 'T' should be at a particular spot, that's a mutation. These changes can vary in how harmful they are, and we'll build a tool to analyze these different variations' harmfulness.

Features:

- 🧬 Evo2 model for variant effect prediction
- 🩺 Predict pathogenicity of single nucleotide variants (pathogenic/benign)
- ⚖️ Comparison view for existing ClinVar classification vs. Evo2 prediction
- 💯 Prediction confidence estimation
- 🌍 Genome assembly selector (e.g., hg38)
- 🗺️ Select genes from chromosome browsing or searching (e.g., BRCA1)
- 🌐 See full reference genome sequence (UCSC API)
- 🧬 Explore gene and variants data (NCBI ClinVar/E-utilities)
- 💻 Python backend deployed with Modal
- 🚀 FastAPI endpoint for variant analysis requests
- ⚡ GPU-accelerated (H100) variant scoring via Modal
- 📱 Responsive Next.js web interface
- 🎨 Modern UI with Tailwind CSS & Shadcn UI

## Evo2 Model

Check out the paper behind the model.

- [Paper](https://www.biorxiv.org/content/10.1101/2025.02.18.638918v1)
- [GitHub Repository](https://github.com/ArcInstitute/evo2)

## Setup

Follow these steps to install and set up the project.

## 🚀 Live Deployment

This application is successfully deployed and running:
- **Backend**: Deployed on Modal with H100 GPU
- **Status**: ✅ Fully operational with all version conflicts resolved
- **Performance**: Optimized for real-time variant analysis with GPU acceleration

## 🛠️ Technical Achievements by Mayank

- ✅ **Resolved Complex Version Conflicts**: Fixed PyTorch/Transformer Engine compatibility issues
- ✅ **Successful H100 GPU Deployment**: Deployed Evo2 model on Modal's serverless infrastructure
- ✅ **Full-Stack Integration**: Connected frontend and backend with proper API communication
- ✅ **Production-Ready**: All errors resolved and system fully operational

### Clone the Repository

```bash
git clone --recurse-submodules https://github.com/Mayank-saraswal/variant-x.git
```

### Install Python

Download and install Python if not already installed. Use the link below for guidance on installation:
[Python Download](https://www.python.org/downloads/)

Create a virtual environment with **Python 3.11** (required for Evo2 model compatibility).

### Backend

Navigate to backend folder:

```bash
cd evo2-backend
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Modal setup:

```bash
modal setup
```

Run on Modal:

```bash
modal run main.py
```

Deploy backend:

```bash
modal deploy main.py
```

### Frontend

Install dependencies:

```bash
cd evo2-frontend
npm i
```

Run:

```bash
npm run dev
```

## 👨‍💻 Developer

**Mayank Saraswal**
- Successfully implemented and deployed the Variant-X platform
- Resolved all technical challenges including version conflicts and GPU deployment
- Created a production-ready application for DNA variant analysis

## 📊 Project Status

- ✅ Backend deployed on Modal with H100 GPU
- ✅ Frontend fully functional with modern UI
- ✅ All version conflicts resolved
- ✅ Real-time variant analysis operational
- ✅ Integration with genomic databases complete

---

*This project demonstrates advanced skiML deployment, full-stack development, and bioinformatics application development.*
