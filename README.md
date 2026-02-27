# 🤖 AWS Bedrock AI Playground

A Python-based project exploring **AWS Bedrock** — Amazon's managed generative AI service. This repo demonstrates multiple AI capabilities including text generation with **Llama 2**, image generation with **Stable Diffusion**, and **Retrieval-Augmented Generation (RAG)** using FAISS vector search.

---

## ✨ Features

- 💬 **Text Generation** — Chat with Meta's Llama 2 model via AWS Bedrock
- 🎨 **Image Generation** — Generate images using Stable Diffusion through AWS Bedrock
- 🔍 **RAG Pipeline** — Query your own documents using FAISS vector search + Bedrock LLMs
- 📦 **Modular Scripts** — Separate, focused scripts for each AI capability

---

## 📁 Project Structure

```
AWSBedRock/
├── app.py              # Main application / RAG pipeline entry point
├── llama2.py           # Text generation using Llama 2 on AWS Bedrock
├── stablediff.py       # Image generation using Stable Diffusion on AWS Bedrock
├── example.py          # Example/demo script for quick testing
├── test.json           # Sample test input/output data
├── viratKohli.png      # Sample image for testing image-related features
├── data/               # Source documents for RAG ingestion
├── faiss_index/        # Persisted FAISS vector index
├── venv/               # Python virtual environment
└── requirement.txt     # Python dependencies
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Cloud AI | AWS Bedrock |
| LLM | Meta Llama 2 |
| Image Gen | Stable Diffusion (via Bedrock) |
| Vector Store | FAISS |
| Language | Python 3 |
| AWS SDK | Boto3 |

---

## ⚙️ Prerequisites

- Python 3.8+
- An **AWS Account** with Bedrock access enabled
- AWS credentials configured locally (`~/.aws/credentials` or environment variables)
- Access to the following Bedrock models:
  - `meta.llama2-13b-chat-v1` (or similar)
  - `stability.stable-diffusion-xl-v1` (or similar)

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ManojVirinchi/AWSBedRock.git
cd AWSBedRock
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On Mac/Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirement.txt
```

### 4. Configure AWS credentials

```bash
aws configure
```

Enter your AWS Access Key ID, Secret Access Key, and preferred region (e.g., `us-east-1`). Make sure Bedrock model access is enabled in your AWS console.

---

## 🧪 Running the Scripts

### 💬 Text Generation with Llama 2
```bash
python llama2.py
```

### 🎨 Image Generation with Stable Diffusion
```bash
python stablediff.py
```

### 🔍 RAG Pipeline (Query your documents)
```bash
python app.py
```
> Place your source documents in the `data/` folder before running. The script will embed them, store the index in `faiss_index/`, and let you query them using natural language.

### ⚡ Quick Demo
```bash
python example.py
```

---

## 🔑 AWS Bedrock Setup

1. Log in to the [AWS Console](https://console.aws.amazon.com/)
2. Navigate to **Amazon Bedrock**
3. Go to **Model Access** and request access to:
   - Meta Llama 2
   - Stability AI Stable Diffusion XL
4. Wait for approval (usually instant for most models)
5. Ensure your IAM user/role has the `bedrock:InvokeModel` permission

---

## 📦 Key Dependencies

Key packages used (see `requirement.txt` for the full list):

- `boto3` — AWS SDK for Python
- `langchain` — LLM orchestration and RAG pipeline
- `faiss-cpu` — Vector similarity search

---
