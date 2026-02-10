# ChessGPT

**A full-stack ML research project exploring pre-training, post-training, and interpretability of large language models on chess game data.
This repository also includes an arena for gameplay against frontier models such as Grok, Claude, GPT, Gemini and Mistral via API.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

ChessGPT is a comprehensive research initiative investigating how large language models learn and represent chess knowledge. This parent repository houses multiple interconnected projects spanning model training, evaluation, interpretability research, and interactive applications.

### Research Questions

- How do transformer models learn to play chess from game notation alone?
- What internal representations emerge during training on chess data?
- How do chess-specialized models compare to frontier LLMs on chess tasks?
- Can we interpret and visualize the "world model" that emerges within these networks?

## Project Structure

This repository contains the following submodules:

| Submodule | Description |
|-----------|-------------|
| [`train_chessgpt`](https://github.com/j-d0g/train_chessgpt) | Framework for training nanoGPT-style chess language models from scratch |
| [`chess_gpt_eval`](https://github.com/j-d0g/chess_gpt_eval) | Evaluation framework for assessing LLM chess-playing abilities |
| [`chess_llm_interpretability`](https://github.com/j-d0g/chess_llm_interpretability) | Research into internal board representations within chess-trained GPT models |
| [`chess_gpt_arena`](https://github.com/j-d0g/chess_gpt_arena) | Interactive arena for playing against and comparing chess LLMs |

## Key Features

### Training Pipeline (`train_chessgpt`)
- NanoGPT-based architecture optimized for chess PGN data
- Configurable model sizes from small to large
- Support for various tokenization strategies
- Checkpointing and training visualization

### Evaluation Suite (`chess_gpt_eval`)
- Standardized benchmarks for chess move prediction
- Legal move rate analysis
- ELO estimation through self-play
- Comparison framework for multiple models

### Interpretability Research (`chess_llm_interpretability`)
- Probing classifiers for internal board state
- Attention pattern visualization
- Feature extraction and analysis
- Emergent world model investigation

### Interactive Arena (`chess_gpt_arena`)
- Play against various chess LLMs in real-time
- Compare frontier models (GPT-4, Claude, Gemini, DeepSeek) vs specialized chess models
- FastAPI backend with React/TypeScript frontend
- Modern drag-and-drop UI with move visualization

## Getting Started

### Clone with Submodules

```bash
# Clone the repository with all submodules
git clone --recurse-submodules https://github.com/j-d0g/chess-gpt.git

# Or if already cloned, initialize submodules
git submodule update --init --recursive
```

### Quick Start

Each submodule has its own README with specific setup instructions. Here's a quick overview:

```bash
# Training a model
cd train_chessgpt
pip install -r requirements.txt
python train.py --config configs/small.yaml

# Running the web arena
cd chess_gpt_arena
./start.sh  # Starts both API and web frontend
```

## Architecture

```
chess-gpt/
├── train_chessgpt/              # Model training framework
├── chess_gpt_eval/              # Evaluation and benchmarking
├── chess_llm_interpretability/  # Interpretability research
└── chess_gpt_arena/             # Interactive web arena (API + frontend)
```

## Research Background

This project builds upon recent work in:
- **Chess as an LLM benchmark** - Using chess as a controlled domain to study language model capabilities
- **Emergent world models** - Investigating whether transformers develop internal representations of game state
- **Mechanistic interpretability** - Understanding how neural networks encode and process information

## Contributing

Contributions are welcome! Please see individual submodule repositories for specific contribution guidelines.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

**Jordan Tran**
University of Manchester
[GitHub](https://github.com/j-d0g)

## Acknowledgments

- Inspired by research from [Lichess](https://lichess.org) and the open chess data community
- Built on the [nanoGPT](https://github.com/karpathy/nanoGPT) architecture by Andrej Karpathy
- Thanks to the interpretability research community for foundational techniques
