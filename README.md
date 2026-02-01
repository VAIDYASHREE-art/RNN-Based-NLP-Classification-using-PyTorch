Overview

This is a basic NLP experiment that demonstrates sequence modeling with a Recurrent Neural Network (RNN).
The model makes a single-token prediction from a closed vocabulary given a QA-style dataset.

(Important Note: This is not a full-fledged sequence-to-sequence QA model generation but a controlled NLP classification experiment for learning purposes.)


Key Concepts Covered-

Text preprocessing and tokenization
Vocabulary creation with unknown token treatment
Embedding layers in NLP
RNN-based sequence modeling
Custom PyTorch Dataset and DataLoader


Tech Stack

Python
PyTorch
Pandas


Dataset

Small QA-style dataset with question and answer pairs
Vocabulary dynamically created from dataset tokens

 
Pipeline Overview

Text normalization and tokenization
Vocabulary creation
Numerical encoding of text
Custom dataset and dataloader
Embedding → RNN → Linear classifier
Training with cross-entropy loss
Softmax-based prediction


Model Architecture

Embedding layer
Simple RNN
Fully connected output layer (vocabulary size)
 
 
Learning Outcomes

Solid grasp of how text data passes through neural networks
Hands-on experience with sequence tensors and hidden states
Understanding of the limitations of simple RNNs for language modeling


Future Improvements

LSTM/GRU implementation
Sequence-to-sequence model architecture

Support for padding and batching

Beam search for prediction
