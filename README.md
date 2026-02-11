**Image Caption Generator using Deep Learning**

**Overview**

This project implements an end-to-end Image Caption Generator that automatically produces natural language descriptions for images. The system combines computer vision and natural language processing by leveraging a CNN encoder for feature extraction and an LSTM decoder for sequence generation.
Developed as part of a Generative AI assignment, the project demonstrates the practical application of deep learning techniques in multimodal AI systems.

**Features**

Automatic caption generation for unseen images
CNN-based feature extraction
LSTM-based caption decoding
Custom vocabulary creation and preprocessing
Sequence padding and tokenization
Interactive web interface using Gradio
Modular and scalable architecture

**Architecture**

**Encoder:**

A pre-trained Convolutional Neural Network extracts high-level visual features from input images.

**Decoder:**

An LSTM network generates captions word-by-word based on the encoded image representation.

**Pipeline:**

Image → CNN Encoder → Feature Vector → LSTM Decoder → Generated Caption

**Dataset**

The model was trained on Flickr8k — available on Kaggle, containing multiple human-written descriptions per image.

**Preprocessing steps included:**

Caption cleaning
Lowercasing and punctuation removal
Vocabulary filtering
Tokenization
Padding to fixed sequence length

**Tech Stack**

Python
PyTorch
Torchvision
NumPy
NLTK
Gradio
