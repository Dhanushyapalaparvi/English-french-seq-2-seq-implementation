# English-to-French Neural Machine Translation using Seq2Seq

A Neural Machine Translation project that translates English sentences into French using a Sequence-to-Sequence (Seq2Seq) architecture with GRU-based Encoder and Decoder networks, implemented using PyTorch.

The project explores the fundamentals of neural machine translation, including text preprocessing, tokenization, vocabulary construction, sequence padding, batching, model training, autoregressive inference, and BLEU score evaluation.

## Project Overview

Neural Machine Translation (NMT) uses deep learning models to translate text from one natural language to another.

This project implements an encoder-decoder architecture in which:

- **Encoder:** Processes the input English sentence and generates a hidden representation.
- **Decoder:** Uses the encoded representation to generate the corresponding French translation token by token.
- **GRU:** Gated Recurrent Units are used to capture sequential information in both the encoder and decoder.

## Architecture

The project follows a traditional Seq2Seq Encoder-Decoder architecture.

```text
English Sentence
       |
       v
Text Preprocessing
       |
       v
Tokenization
       |
       v
Vocabulary Encoding
       |
       v
GRU Encoder
       |
       v
Context Representation
       |
       v
GRU Decoder
       |
       v
French Translation
```

## Features Implemented

- English and French text preprocessing.
- Tokenization and vocabulary construction.
- Special token handling, including SOS, EOS, and PAD.
- Custom PyTorch Dataset implementation.
- Custom `collate_fn` for batching and padding variable-length sequences.
- GRU-based Encoder and Decoder implementation.
- Embedding layers for source and target tokens.
- Teacher forcing during training.
- Training and validation loops.
- Loss calculation and optimization.
- Autoregressive inference using greedy decoding.
- Evaluation using the SacreBLEU metric.

## Dataset

The dataset consists of parallel English-French sentence pairs, where each English sentence is associated with its corresponding French translation.

| Dataset Split | Number of Samples |
|---|---:|
| Training | 2,400 |
| Validation | 300 |
| Testing | 300 |
| **Total** | **3,000** |

## Model Configuration

| Parameter | Value |
|---|---|
| Architecture | Seq2Seq |
| Encoder | GRU |
| Decoder | GRU |
| Embedding Dimension | 128 |
| Hidden Dimension | 256 |
| Number of GRU Layers | 1 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Training Epochs | 10 |
| Framework | PyTorch |

## Evaluation

The trained model was evaluated on 300 test samples using SacreBLEU.

| Metric | Score |
|---|---:|
| SacreBLEU | 3.15 |
| Unigram Precision | 30.65% |
| Bigram Precision | 4.86% |
| Trigram Precision | 1.53% |
| 4-gram Precision | 0.43% |

The results represent the initial GRU-based Seq2Seq baseline. They provide a starting point for understanding the performance of a basic encoder-decoder translation model.

## Technologies Used

- Python
- PyTorch
- NumPy
- NLTK / Python text preprocessing utilities
- SacreBLEU
- Jupyter Notebook

**Note:** This project was implemented as a hands-on learning exercise to understand the internal working of neural machine translation and Seq2Seq architectures.
