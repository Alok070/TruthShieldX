# TruthShieldX

## Introduction

TruthShieldX is an advanced misinformation detection framework designed to identify deceptive news articles, even when the same information is rewritten using different linguistic styles. The system focuses on building resilient fake news classifiers that remain effective against stylistic manipulation and adversarial reframing.

The solution is powered by transformer-based language models, specifically fine-tuned RoBERTa architectures, and is evaluated across multiple rewritten news variants to measure robustness and generalization capabilities.

---

## Key Capabilities

* Detection of misleading and authentic news content
* Supports both:

  * Binary classification (Fake / Real)
  * Multi-class classification (4 categories)
* Robustness testing against multiple news rewriting styles:

  * Objective
  * Neutral
  * Emotional
  * Sensationalized
* Compatible with several benchmark datasets:

  * Politifact
  * GossipCop
  * LUN
* Detailed performance reporting using:

  * Accuracy
  * Precision
  * Recall
  * F1-Score
* Visualization utilities for model evaluation
* Standalone headline prediction interface

---

## Repository Layout

```
TruthShieldX/
├── checkpoints/                 # Saved model weights
├── data/
│   ├── news_articles/           # Source news datasets
│   ├── adversarial_test/        # Reframed evaluation sets
│   ├── reframings/              # Augmented article variations
│   └── veracity_attributions/   # Ground-truth labels
├── logs/                        # Training and evaluation logs
├── outputs/                     # Charts and analysis results
├── src/
│   ├── truthshieldx.py          # Core model implementation
│   ├── baseline_model.py        # Baseline architecture
│   └── headline_predictor.py    # Headline inference utility
├── utils/
│   └── data_loader.py           # Dataset processing utilities
└── train.sh                     # Training automation script
```

---

## Setup Instructions

### 1. Clone the Repository

```
git clone https://github.com/your-username/TruthShieldX.git
cd TruthShieldX
```

### 2. Install Dependencies

```
pip install torch transformers numpy pandas scikit-learn tqdm matplotlib seaborn
```

### 3. Download Model Assets

The repository stores large model files using Git LFS.

```
git lfs pull
```

---

## Running the Project

### Model Training

Launch training using:

```
sh train.sh
```

Alternatively, customize hyperparameters directly from the command line:

```
python src/truthshieldx.py \
    --dataset_name politifact \
    --batch_size 4 \
    --n_epochs 5 \
    --iters 10
```

### Supported Datasets

| Dataset    | Description                      |
| ---------- | -------------------------------- |
| politifact | Political news articles          |
| gossipcop  | Entertainment and celebrity news |
| lun        | Liar Unlabeled News dataset      |

---

### Performance Evaluation

After training, the framework automatically evaluates the model on:

* Original test data
* Objective reframing set
* Neutral reframing set
* Emotional reframing set
* Sensational reframing set

Generated metrics are stored inside the `logs/` directory.

To create visual performance reports:

```
cd outputs
python visualize_logs.py
```

The generated figures help compare model behavior across datasets and adversarial scenarios.

---

### Headline Prediction

To classify a single news headline:

```
cd src
python headline_predictor.py
```

Enter a headline when prompted, and the system will return:

* Multi-class prediction
* Binary authenticity prediction

---

## Architecture Overview

TruthShieldX is built on a fine-tuned RoBERTa backbone featuring:

* Dual prediction heads

  * Four-class classification layer
  * Binary classification layer
* Maximum sequence length of 512 tokens
* Training on style-diverse and augmented datasets
* Evaluation across multiple adversarial news transformations

This design enables the model to focus on semantic meaning rather than superficial writing patterns.

---

## Experimental Results

The framework demonstrates strong performance across multiple datasets:

| Dataset    | Accuracy |
| ---------- | -------- |
| LUN        | ~92.8%   |
| Politifact | ~79.3%   |
| GossipCop  | ~76.1%   |

Evaluation on adversarially rewritten articles indicates that the model maintains reliable performance even when news content is stylistically altered.

Detailed results can be found within the generated log files.

---

## Planned Enhancements

### Learning Rate Warm-Up Strategy

**Proposed Update**

Introduce a gradual learning rate warm-up phase using the Transformers scheduler during the initial portion of training.

**Expected Benefits**

* More stable optimization during early training
* Reduced risk of disruptive gradient updates
* Improved convergence behavior
* Potential gains in F1-score, especially on lower-performing datasets such as GossipCop

---

### Synonym-Based Data Augmentation

**Proposed Update**

Extend current augmentation techniques by replacing selected nouns and adjectives with semantically similar alternatives using WordNet.

**Expected Benefits**

* Reduced dependency on specific keywords
* Better semantic understanding
* Enhanced generalization capability
* Increased robustness against lexical manipulation

---

## Acknowledgements

Special thanks to the open-source research community for providing datasets, transformer architectures, and evaluation resources that enabled this work.
