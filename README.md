# Data Mining and Applied NLP

Coursework for ISA5810 Data Mining, National Tsing Hua University (2025).

#### Overview

Notebook-based exercises in natural language processing, machine learning and generative AI. Course-provided notebooks are retained alongside homework and experimental outputs.

#### Repository guide

- `DM2025-Lab2-Homework.ipynb`: homework
- `DM2025-Lab2-Master-Phase_*.ipynb`: course reference notebooks
- `DM2025-Lab2-Optional-Ollama.ipynb`: optional local model exercise
- `data/`, `GoogleNews/`: data and model-related resources
- `instructions/`: original environment and model setup guides
- `results/`, `segmentation_outputs/`: experiment outputs
- `config/`: experiment configuration

#### Setup

Install uv and use the Python 3.11.0 version specified by the project.

```bash
uv sync
uv run jupyter lab
```

Read [environment setup](instructions/environment_setup.pdf) before running Phase 1 and [Gemini setup](instructions/gemini_setup.pdf) before Phase 2. For optional local models see [Ollama setup](instructions/ollama_setup.pdf).

Never commit API keys. Additional model downloads and local resources may be required. Setup has not been runtime-tested.

#### Course attribution

Original course materials are provided by the NTHU ISA5810 teaching team. See the repository license and [course tutorial channel](https://www.youtube.com/@NTHU_ISA5810_DataMining).
