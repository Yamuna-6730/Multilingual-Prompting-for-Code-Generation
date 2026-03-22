# CodeLingua-Bench
Cross-Linguistic Performance of Multilingual Prompts in Code Generation

---

## Overview

CodeLingua-Bench is a multilingual benchmark designed to analyze how prompt language influences code generation efficiency in large language models (LLMs).

This repository contains the dataset, preprocessing pipeline, statistical analysis, and visualizations used to evaluate cross-linguistic performance across 30 languages.

---

## Key Highlights

- Evaluation across 30 natural languages  
- Code generation using GPT-4  
- Execution-based efficiency metrics  
- Statistical validation (ANOVA, correlation, confidence intervals)  
- Analysis of output characteristics such as verbosity and structural complexity  

---

## Repository Structure

.
├── 01_data_preprocessing.ipynb  
├── 02_statistical_analysis.ipynb  
├── 03_enhanced_data_analysis.ipynb  
├── 04_visualization.ipynb  
│  
├── CodeLingua-Bench.xlsx  
├── CodeLingua_Bench_Validated.xlsx  
│  
└── README.md  

---

## Description of Files

- 01_data_preprocessing.ipynb  
  Performs data cleaning, feature engineering, and dataset enrichment.

- 02_statistical_analysis.ipynb  
  Contains ANOVA tests, correlation analysis, and confidence interval computation.

- 03_enhanced_data_analysis.ipynb  
  Provides analysis on the enriched dataset with additional features.

- 04_visualization.ipynb  
  Generates plots and figures used in the paper.

- CodeLingua-Bench.xlsx  
  Original dataset.

- CodeLingua_Bench_Validated.xlsx  
  Enhanced dataset with computed features and validation metrics.

---

## Dataset Description

The dataset consists of 30 programming problems translated into 30 languages, along with corresponding generated Python code.

Each entry includes:

- Prompt Language  
- Prompt Text  
- Generated Code  
- Lines of Code (LOC)  
- Execution Time  
- Code Efficiency Index (CEI)  
- Execution Stability (ES)  
- Language Efficiency Score (LES)  
- Input Tokens  
- Output Tokens  
- Cyclomatic Complexity  
- Language Family  

---

## Evaluation Metrics

- Execution Time (t): Runtime performance  
- Execution Stability (ES): ES = 1 / t  
- Code Efficiency Index (CEI): CEI = 1 / (t × LOC)  
- Language Efficiency Score (LES): LES = ES × CEI  

---

## Statistical Analysis

The following statistical methods are used:

- ANOVA for cross-language comparison  
- Correlation analysis to identify influencing factors  
- 95% confidence intervals for stability assessment  

---

## Usage

Clone the repository:
git clone https://github.com/Yamuna-6730/Multilingual-Prompting-for-Code-Generation.git

Install dependencies:
pip install pandas numpy matplotlib seaborn scipy radon tiktoken

Run notebooks in order:
1. 01_data_preprocessing.ipynb  
2. 02_statistical_analysis.ipynb  
3. 03_enhanced_data_analysis.ipynb  
4. 04_visualization.ipynb  

---

## Reproducibility

All results reported in the study can be reproduced using the provided dataset and notebooks.

---

## Paper

This repository supports a research paper currently under review. The publication link will be added after acceptance.

---

## Notes

- Prompts were translated using automated tools and validated via back-translation  
- Code execution was performed in a controlled environment  
- The study focuses on algorithmic tasks  

---

## Authors

Madhuri Nakkella    
Dr. B. Manikyala Rao  
K. N. V. Ramya Devi  
Dhanshree Mukund Pande  
Yamuna Latchipatruni
---

## License

This project is released under the MIT License.

---

## Acknowledgment

If you use this work, please consider citing the associated paper (details will be added after publication).