# In Search of a Translator: Using AI to Evaluate What's Lost in Translation

A computational analysis of literary translation using Large Language Models (LLMs) to assess stylometric and emotional patterns in Marcel Proust's *À la recherche du temps perdu*.

## Overview

This repository contains the code and analysis for the paper "In search of a translator: using AI to evaluate what's lost in translation" (Elkins, 2024), published in *Frontiers in Computer Science*.

Traditional machine translation metrics often fail to capture the creative dimensions of literary translation. This project uses advanced AI techniques—including stylometry and sentiment analysis with state-of-the-art multilingual LLMs—to evaluate how well translations preserve the reading experience across languages.

## Key Features

- **Diachronic stylometric analysis** tracking lexical richness and diversity over narrative time
- **Ensemble sentiment analysis** comparing VADER, TextBlob, BERTmulti, and Mistral 7B
- **Cross-linguistic evaluation** of French original vs. three major English translations
- **Quantitative methods** for assessing previously undertheorized aspects of literary translation

## Case Study

We analyze the first volume of Marcel Proust's *À la recherche du temps perdu* (*In Search of Lost Time*) and three English translations:

- **C.K. Scott Moncrieff** (1922) - *Remembrance of Things Past*
- **Revised by D.J. Enright** (1992) - *In Search of Lost Time*
- **Lydia Davis** (2004) - *Swann's Way*

These translations represent different translation philosophies, from literal fidelity to creative naturalization.

## Key Findings

- **Lexical richness** decreases over narrative time in the French original, a pattern only partially captured by translations
- **Emotional arc** forms a distinctive "W" shape in the second half, with Davis translation coming closest to the original
- **Mistral LLM** significantly outperforms earlier models for multilingual sentiment analysis
- Translations show "flattening" of stylistic variation compared to the original

## Methods

**Stylometric Analysis:**
- Multiple lexical diversity metrics (Type-Token Ratio, Yule's K, Herdan's Vm, Simpson's D)
- Diachronic visualization using moving averages
- Implemented via [AI-LIT repository](https://github.com/jon-chun/AI-LIT)

**Sentiment Analysis:**
- Ensemble approach: VADER, TextBlob, BERTmulti, Mistral 7B
- Z-score normalization for cross-model comparison
- Row-level analysis for detailed emotional arc tracking

## Repository Structure
```
├── data/              # Text files (French original and English translations)
├── notebooks/         # Analysis notebooks
├── graphs/            # Generated visualizations
├── src/               # Core analysis code
└── README.md
```

## Installation
```bash
# Clone repository
git clone https://github.com/yourusername/proust-translation-analysis.git
cd proust-translation-analysis

# Install dependencies
pip install -r requirements.txt

# For Mistral analysis via Ollama
ollama pull mistral
```

## Usage

See individual notebooks in `/notebooks` for detailed analysis workflows.

## Citation

If you use this code or methodology in your research, please cite:
```bibtex
@article{elkins2024translator,
  title={In search of a translator: using AI to evaluate what's lost in translation},
  author={Elkins, Katherine},
  journal={Frontiers in Computer Science},
  volume={6},
  pages={1444021},
  year={2024},
  publisher={Frontiers},
  doi={10.3389/fcomp.2024.1444021}
}
```

## Acknowledgments

- Built using the [AI-LIT](https://github.com/jon-chun/AI-LIT) framework by Jon Chun
- Supported by a Faculty Research Development Grant from Kenyon College

## License

This project is licensed under the Creative Commons Attribution License (CC BY).

## Contact

Katherine Elkins - elkinsk@kenyon.edu  
KDHLab, Integrated Program in Humane Studies, Kenyon College

---

**Keywords:** Large Language Models (LLMs), Translation, Artificial Intelligence, GPT4o, Sentiment Analysis, Stylometry, Mistral, GenAI
