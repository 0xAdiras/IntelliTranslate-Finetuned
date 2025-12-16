# IntelliTranslate - Finetuned

An advanced machine translation toolkit powered by large language models with intelligent context-aware retrieval and domain-specific fine-tuning capabilities.

## 🎯 Overview

IntelliTranslate leverages state-of-the-art large language models (Mistral 7B, NLLB-200) with specialized fine-tuning for domain-adaptive machine translation. The system integrates fuzzy match retrieval to provide contextual examples during translation, enhancing consistency and ensuring adherence to domain-specific terminology and style.

**Key Features:**

- Data preprocessing and cleaning for translation datasets
- Semantic-based fuzzy match retrieval using embeddings and FAISS indexing
- Fine-tuning of LLMs with QLoRA for efficient training
- Multi-model inference (Mistral, NLLB-200, ChatGPT, vLLM)
- Comprehensive evaluation metrics (BLEU, chrF++, TER, COMET)
- Support for multiple language pairs (ES-EN, EN-FR, EN-PT, EN-SW, SW-EN)

## 📋 Prerequisites

- Python 3.8+
- CUDA-compatible GPU (recommended for fine-tuning)
- 16GB+ RAM

## 🚀 Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd IntelliTranslate-Finetuned
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

## 📁 Project Structure

```
├── 01-data-preprocessing.ipynb          # Data cleaning and preprocessing
├── 02-fuzzy-match-retrieval.ipynb       # Semantic matching with FAISS
├── 03-mistral-finetuning.ipynb          # Fine-tune Mistral 7B
├── 04-convert-to-ctranslate2.ipynb      # Convert models to CTranslate2 format
├── 05-mistral-inference.ipynb           # Inference with Mistral
├── 06-nllb-inference.ipynb              # Inference with NLLB-200
├── 07-nllb-finetuning.ipynb             # Fine-tune NLLB-200
├── 08-nllb-oneshot-finetuning.ipynb     # One-shot fine-tuning for NLLB
├── 09-chatgpt-inference.ipynb           # ChatGPT API integration
├── 10-evaluation-metrics.ipynb          # Evaluate with BLEU, chrF++, TER, COMET
├── 11-vllm-inference.ipynb              # vLLM inference optimization
├── data/                                # Training and test datasets
│   ├── en-fr/                           # English-French data
│   ├── en-pt/                           # English-Portuguese data
│   ├── en-sw/                           # English-Swahili data
│   ├── es-en/                           # Spanish-English data
│   └── sw-en/                           # Swahili-English data
└── requirements.txt                     # Python dependencies
```

## 📊 Data

The project supports multiple language pairs with training and test datasets:

### Dataset Format

- **Training Data**: Source-target translation pairs
- **Context Dataset**: Larger corpus for fuzzy match retrieval (50,000+ pairs)
- **Retrieved Data**: Pairs with similarity scores and fuzzy matches

### Supported Language Pairs

- Spanish ↔ English (ES-EN)
- English ↔ French (EN-FR)
- English ↔ Portuguese (EN-PT)
- English ↔ Swahili (EN-SW)
- Swahili ↔ English (SW-EN)

## 🔄 Workflow

### 1. Data Preparation

Start with `01-data-preprocessing.ipynb` to:

- Clean and filter datasets
- Remove duplicates
- Handle sentence length constraints

### 2. Fuzzy Match Retrieval

Use `02-fuzzy-match-retrieval.ipynb` to:

- Generate embeddings using Sentence Transformers
- Build FAISS indices for semantic search
- Retrieve contextual translation pairs

### 3. Model Fine-tuning

Choose your model and fine-tune:

- **Mistral 7B**: Use `03-mistral-finetuning.ipynb`
- **NLLB-200**: Use `07-nllb-finetuning.ipynb`

Fine-tuning uses:

- QLoRA for efficient 4-bit training
- Zero-shot and one-shot prompt formats
- Domain-specific medical datasets

### 4. Model Conversion (Optional)

Convert fine-tuned models to CTranslate2 format for optimized inference using `04-convert-to-ctranslate2.ipynb`

### 5. Inference

Perform translation with your preferred model:

- `05-mistral-inference.ipynb` - Mistral with CTranslate2
- `06-nllb-inference.ipynb` - NLLB-200 with CTranslate2
- `09-chatgpt-inference.ipynb` - ChatGPT API
- `11-vllm-inference.ipynb` - vLLM for optimized serving

### 6. Evaluation

Evaluate translation quality using `10-evaluation-metrics.ipynb`:

- BLEU Score
- chrF++ Score
- TER (Translation Edit Rate)
- COMET Score

## 🛠️ Key Technologies

| Component       | Technology                                 |
| --------------- | ------------------------------------------ |
| **Models**      | Mistral 7B, NLLB-200, ChatGPT              |
| **Fine-tuning** | QLoRA, Hugging Face Transformers, PEFT     |
| **Embeddings**  | Sentence-Transformers, Multilingual models |
| **Retrieval**   | FAISS (Facebook AI Similarity Search)      |
| **Inference**   | CTranslate2, vLLM                          |
| **Evaluation**  | BLEU, chrF++, TER, COMET                   |

## 📝 Notebooks Guide

### Data & Retrieval

- **01-data-preprocessing.ipynb**: Clean medical translation datasets
- **02-fuzzy-match-retrieval.ipynb**: Build semantic similarity index

### Fine-tuning

- **03-mistral-finetuning.ipynb**: QLoRA fine-tuning for Mistral 7B
- **07-nllb-finetuning.ipynb**: Fine-tune NLLB-200
- **08-nllb-oneshot-finetuning.ipynb**: One-shot learning setup

### Model Conversion

- **04-convert-to-ctranslate2.ipynb**: Optimize for CTranslate2 inference

### Inference

- **05-mistral-inference.ipynb**: Run Mistral translations
- **06-nllb-inference.ipynb**: Run NLLB-200 translations
- **09-chatgpt-inference.ipynb**: Integrate ChatGPT API
- **11-vllm-inference.ipynb**: Serve with vLLM

### Evaluation

- **10-evaluation-metrics.ipynb**: Comprehensive evaluation suite

## 💡 Usage Examples

### Basic Translation (Mistral)

```python
# See 05-mistral-inference.ipynb for complete example
# Load fine-tuned model and translate text with fuzzy match context
```

### Batch Evaluation

```python
# See 10-evaluation-metrics.ipynb
# Evaluate translations across multiple metrics
```

## 🔑 Key Parameters

### Fine-tuning Configuration

- **Learning Rate**: 2e-4
- **Batch Size**: 4
- **Epochs**: 3
- **Quantization**: 4-bit
- **LoRA Rank**: 64

### Retrieval Configuration

- **Embedding Model**: Multilingual-MiniLM-L12
- **Similarity Threshold**: Variable
- **Top-k Results**: 1 (one-shot)

## 🤝 Contributing

Contributions are welcome! Feel free to:

- Report issues
- Suggest improvements
- Submit pull requests

## 📄 License

This project is open source and available under the MIT License.

## 📞 Support

For questions or issues:

- Open an issue on GitHub
- Check existing notebooks for examples
- Review configuration parameters in each notebook

## 🙏 Acknowledgments

Built with:

- [Hugging Face Transformers](https://huggingface.co/transformers/)
- [PEFT (Parameter-Efficient Fine-Tuning)](https://github.com/huggingface/peft)
- [Sentence-Transformers](https://www.sbert.net/)
- [FAISS](https://github.com/facebookresearch/faiss)
- [CTranslate2](https://github.com/OpenNMT/CTranslate2)

---

**Project**: IntelliTranslate - Finetuned  
**Last Updated**: December 2025
