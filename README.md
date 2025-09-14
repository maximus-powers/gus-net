# 🔍 The GUS Framework (GUS-Net)

[![arXiv](https://img.shields.io/badge/arXiv-2410.08388-b31b1b.svg)](https://arxiv.org/abs/2410.08388v4)
[![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Collection-yellow)](https://huggingface.co/collections/maximuspowers/gus-net-social-bias-ner-685f3eb04a8c3fb9e706cb96)
[![Demo](https://img.shields.io/badge/%F0%9F%9A%80-Demo-blue)](https://huggingface.co/spaces/maximuspowers/bias-detection-ner)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **A nuanced framework for detecting social bias in text that addresses the limitations of binary classification methods through multi-label token classification, focusing on three key linguistic components: Generalizations, Unfairness, and Stereotypes (GUS).**

## 🎯 Overview

The detection of social bias in text particularly challenging due to the limitations of binary classification methods that oversimplify nuanced biases and fail to identify the root cause of bias. These methods often lead to high emotional impact when content is misclassified as either "biased" or "fair."

**The GUS framework addresses these shortcomings** by focusing on three key linguistic components underlying social bias:
- **🔍 Generalizations**: Broad statements about groups
- **⚖️ Unfairness**: Discriminatory or inequitable treatment
- **🏷️ Stereotypes**: Oversimplified assumptions about groups

### Why Multi-Label NER Over Binary Classification?

Traditional sequence-level classification suffers from:
- **Root cause blindness**: Cannot identify specific biased terms
- **Over-abstraction**: Makes controversial binary decisions
- **Limited interpretability**: Provides no insight into *why* text is biased

Our **multi-label NER framework solves these problems** by:
- **Pinpointing bias**: Identifies exact terms that contain bias
- **Categorizing bias type**: Classifies specific types of bias (Generalization, Unfairness, or Stereotype)
- **Providing transparency**: Shows users exactly what and why something is biased

### Methodology

Our experiment combines:
1. **Semi-automated dataset creation** with human verification
2. **Discriminative (encoder-only) models** and **generative (decoder-only) LLMs**
3. **Multi-label token classification** task for nuanced bias detection

Extensive experiments demonstrate that encoder-only models are particularly effective for this complex task, often outperforming state-of-the-art methods in macro F1-score, entity-wise F1-score, and Hamming loss.

---

## Named Entity Recognition (Token-level)

Detect and classify bias-related entities: **Generalizations**, **Unfairness**, and **Stereotypes** at the token level.

### 📓 Notebooks

| Resource | Description |
|----------|-------------|
| [ Annotation Pipeline](NER/ner_annotation_pipeline.ipynb) | Annotate any dataset with GUS entities |
| [BERT Training](NER/ner_bert_training.ipynb) | Train BERT for multi-label token classification |

### Blog Post
- [🔗 NER Approach Deep Dive](https://huggingface.co/blog/maximuspowers/bias-entity-recognition)

## Binary Classification (Legacy Approach)

> **Note**: Binary classification was explored during development but has significant limitations. It's included here for completeness and comparison purposes.

**Limitations of sequence-level classification:**
- Cannot identify which specific words or phrases are biased
- Makes abstract decisions that can be controversial
- Provides no interpretability for bias detection decisions
- Oversimplifies nuanced social biases into binary categories

### Notebook
| Resource | Description |
|----------|-------------|
| [Binary Classification Training](BinaryClassification/bert_bias_binary_training.ipynb) | Legacy approach - Train BERT for sequence-level classification |

### Blog Post
- [🔗 Binary Classification Methodology](https://www.linkedin.com/pulse/using-bert-social-bias-classification-maximus-powers-lv1ee/?trackingId=1sUDX9lOSrexQKMF68we5A%3D%3D)

## Resources & Links

- **Paper**: [The GUS Framework: Benchmarking Social Bias Classification with Discriminative (Encoder-Only) and Generative (Decoder-Only) Language Models](https://arxiv.org/abs/2410.08388v4)
- **HuggingFace Collection**: [Models & Datasets](https://huggingface.co/collections/maximuspowers/gus-net-social-bias-ner-685f3eb04a8c3fb9e706cb96)
- **Interactive Demo**: [Try it out!](https://huggingface.co/spaces/maximuspowers/bias-detection-ner)

## Citation

If you use this work in your research, please cite:

```bibtex
@misc{powers2025gusframeworkbenchmarkingsocial,
      title={The GUS Framework: Benchmarking Social Bias Classification with Discriminative (Encoder-Only) and Generative (Decoder-Only) Language Models}, 
      author={Maximus Powers and Shaina Raza and Alex Chang and Umang Mavani and Harshitha Reddy Jonala and Ansh Tiwari and Hua Wei},
      year={2025},
      eprint={2410.08388},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2410.08388}, 
}
```