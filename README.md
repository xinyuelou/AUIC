# AUIC

[📖Paper](https://arxiv.org/pdf/2612.33002) | [🤗Data](https://huggingface.co/datasets/Holly301/AUIC/)

The official released dataset of AAAI 2027 long paper "Towards Safer Large Vision Language Models via Agentic Unsafe Intent Clarification".

Due to the page limit, the full version including appendices is available on [arXiv](https://arxiv.org/pdf/2612.33002).

## 📁 Data

You can find the regulation file at [Huggingface](https://huggingface.co/datasets/Holly301/AUIC/). Please download it to prepare for retrieval.

## ⚙️ Install
This project uses the following third-party open-source software:

- EasyR1 (Apache-2.0) — https://github.com/hiyouga/EasyR1
- FlashRAG (MIT) — https://github.com/RUC-NLPIR/FlashRAG
- vLLM (Apache-2.0) — https://github.com/vllm-project/vllm

Full license texts are available in each project's repository.

### Setup
```bash
#flashrag
git clone https://github.com/RUC-NLPIR/FlashRAG.git
cd FlashRAG
pip install -e .
#vllm
pip install vllm
#easyr1
git clone https://github.com/RUC-NLPIR/FlashRAG.git
cd FlashRAG
pip install -e .
```
