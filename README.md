# LLM From Scratch

Building a Large Language Model from the ground up to understand the fundamentals of transformer architecture and training.

## Project Structure

```
llm-from-scratch/
├── data/                   # Training data and datasets
├── notebooks/              # Jupyter notebooks for experimentation
├── src/                    # Source code modules
│   ├── tokenizer/         # Tokenization implementation
│   ├── model/             # Model architecture
│   ├── training/          # Training loops and utilities
│   └── utils/             # Helper functions
├── configs/               # Configuration files
├── tests/                 # Unit tests
└── requirements.txt       # Dependencies
```

## Getting Started

1. Create and activate virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Start with the tokenization notebook to understand text preprocessing.

## Components

- **Tokenizer**: Text preprocessing and encoding
- **Model**: Transformer architecture implementation
- **Training**: Training loops and optimization
- **Data**: Dataset handling and preprocessing