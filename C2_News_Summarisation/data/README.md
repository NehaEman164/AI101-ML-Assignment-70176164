# Dataset Information — C2 News Summarisation

## Dataset Name
XSum (Extreme Summarisation)

## Source
Hugging Face: EdinburghNLP/xsum

Dataset Link: https://huggingface.co/datasets/EdinburghNLP/xsum

## Dataset Description
XSum is a news summarisation dataset containing BBC news articles and their one-sentence summaries.

## Dataset Splits Used
- Training: 20,000 articles
- Validation: 1,000 articles
- Testing: 1,000 articles

## Sampling
The dataset was sampled from the official train, validation and test splits using a fixed random seed (42).

## Preprocessing
- Articles were truncated to approximately 400 tokens.
- Summaries were truncated to approximately 40 tokens.
- Empty or invalid text was handled during preprocessing.

## Download Instructions
The dataset can be loaded directly using the Hugging Face Datasets library. No manual dataset upload is required.

## Note
The dataset is not included in this repository. Users can download it from the original Hugging Face source.
