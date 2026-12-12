# Lexora — Medical Question-Answering Bot

Lexora is a **Medical Question-Answering System** built using Natural Language Processing (NLP) techniques and the MedQuAD dataset.

The system accepts an English medical question, predicts its question type, and retrieves a relevant stored answer by comparing the input question with existing medical questions in the dataset.

Lexora uses a retrieval-based approach rather than generating new medical answers.

---

## Project Overview

The main goal of Lexora is to provide an interactive system that can understand the category of a medical question and retrieve a relevant answer from a structured medical Question–Answer dataset.

The system consists of two main components:

1. **Question-Type Classification:** Predicts the category of the user's medical question.
2. **Answer Retrieval:** Finds the most similar stored question and returns its associated answer.

## Key Features

- Medical question preprocessing and normalization.
- Question-type classification.
- Multiple text representation techniques.
- Sparse and dense text representations.
- Similarity-based answer retrieval.
- Ranked candidate matching.
- Interactive Gradio demo.
- No external AI APIs or Transformer models.

## Dataset

The project uses **MedQuAD**, a collection of medical Question–Answer pairs sourced from NIH websites.

**Dataset:** [MedQuAD on Hugging Face](https://huggingface.co/datasets/lavita/MedQuAD)

### Dataset Preparation

The original loaded dataset contained 47,441 records.

After removing records with missing answers and exact duplicate Question–Answer pairs, the final cleaned dataset contained **16,359 records**.

### Data Splitting

A leakage-aware splitting strategy was applied using document IDs, document URLs, and normalized questions to reduce overlap between the training, validation, and test sets.

| Dataset Split | Number of Records |
|---|---:|
| Training | 11,727 |
| Validation | 2,141 |
| Testing | 2,491 |

## Methodology

### 1. Text Preprocessing

The preprocessing pipeline includes:

- Lowercasing.
- Punctuation handling.
- Whitespace normalization.
- Preserving important medical terms and negations.
- Keeping the original questions and answers.

### 2. Text Representation

The following techniques were explored:

- Bag-of-Words (BoW).
- TF-IDF (Unigrams and Bigrams).
- Word2Vec.
- FastText.

### 3. Question-Type Classification

The following classification models were evaluated:

- Majority-Class Baseline.
- Multinomial Naive Bayes.
- Logistic Regression.

Evaluation metrics include Accuracy, Macro-Precision, Macro-Recall, Macro-F1, and Weighted-F1.

### 4. Answer Retrieval

The system compares the input question with stored questions using:

- TF-IDF Cosine Similarity.
- Word2Vec Cosine Similarity.
- Custom Cosine Similarity.
- Jaccard Similarity.

Retrieval performance was evaluated using Hit@1, Hit@5, and Mean Reciprocal Rank (MRR).

## Experimental Results

### Question-Type Classification

Logistic Regression with TF-IDF unigram features achieved the best reported test performance.

| Model | Representation | Accuracy | Macro-F1 |
|---|---|---:|---:|
| Majority Baseline | Most Frequent Class | 0.2782 | 0.0290 |
| Multinomial Naive Bayes | BoW Unigram | 0.9968 | 0.9885 |
| Logistic Regression | TF-IDF Unigram | **0.9988** | **0.9982** |

### Answer Retrieval

The selected TF-IDF bigram cosine retrieval model achieved:

| Metric | Test Result |
|---|---:|
| Hit@1 | 0.4419 |
| Hit@5 | 0.6744 |
| MRR | 0.5559 |

*Note: Retrieval results were calculated on 86 eligible test queries, not the entire test set.*

## Project Resources

All project datasets, processed files, trained models, representations, experimental results, and final deliverables are organized in the shared Google Drive.

### Main Project Google Drive

[Open Complete Lexora Project Folder](https://drive.google.com/drive/folders/1RXJB-Ruh9xSUMrVw4wcN0CYayEFenAHm?usp=sharing)

### Individual Resource Folders

- [Dataset and Processed Data](https://drive.google.com/drive/folders/1Y0VyEjAAXYTLFWxo8RKNLLyI-bBITjoo)
- [Trained Models and Artifacts](https://drive.google.com/drive/folders/18RCB9ZFB39QEM-XHdT-15lZASeQkadV1)
- [Text Representations](https://drive.google.com/drive/folders/17OdW1KYktuYR_ORcqnBQT1fMzv3IWkfO)
- [Experimental Results](https://drive.google.com/drive/folders/1fChloU8IIZcsR49_dF-raFVROaKqc-pE)

### Google Colab Notebooks

- [Main Project Notebook](https://colab.research.google.com/drive/1yjKnOMqO1SyH6_e-KNvgZWys8qmuLm0j?usp=sharing)
- [Interactive Demo Notebook](https://colab.research.google.com/drive/1YOQ_GuBh8ZkucsuumHJER8E3v1Tb-FQn?usp=sharing)

### Final Project Deliverables

- [Technical Report (PDF)](https://drive.google.com/drive/folders/1LmLsE7LEieciWumbETn-YjDDr7TCgroD)
- [Final Presentation](https://drive.google.com/drive/folders/1cq-n_kIuuTgoYhBLIr2tevmwt7wmwhMZ)
- [Demo Video](https://drive.google.com/drive/folders/1BJK-LOz-r6RTU8g0sVAeBaLS6IFEEaAH)

For additional project resource links, refer to [links.txt](links.txt).

## Demo

Lexora provides an interactive **Gradio web interface** that allows users to submit medical questions and view the predicted question type and retrieved answer.

### Run the Demo Using Google Colab

The demo was developed and executed using Google Colab.

Follow these steps to run it:

**1. Open the Demo Notebook**

Open the project's demo notebook using the following link:

[Open Lexora Demo Notebook in Google Colab](https://colab.research.google.com/drive/1YOQ_GuBh8ZkucsuumHJER8E3v1Tb-FQn?usp=sharing)

**2. Set Up the Environment**

Open the notebook and execute the setup cells to install the required Python libraries and initialize the environment.

**3. Load the Required Files**

Make sure the required trained models, vectorizers, and project files are available in the locations specified by the notebook. If the notebook uses Google Drive, connect your Google account and mount Drive when prompted.

**4. Run the Notebook**

Execute the notebook cells sequentially, from the setup and loading steps to the final Gradio application cell.

**5. Launch the Gradio Interface**

Run the final cell to launch the Gradio application. When configured to create a public share link, Colab will display a Gradio URL.

Open the generated URL to access the Lexora interface.

### How to Use the Demo

1. Open the Lexora web interface.
2. Enter an English medical question in the input field.
3. Click the Analyze button.
4. View the predicted question type and its confidence.
5. Review the retrieved medical answer and its matching information.

*Note: The Google Colab runtime must remain active while using a demo launched from that session. The generated Gradio share link is temporary and may stop working when the runtime disconnects.*

---

**Important:** Lexora is an educational NLP project. It retrieves stored medical information and is not intended to provide medical diagnoses or replace professional medical advice.

---

**LEXORA — Medical Question-Answering Bot**  
AI407 — Natural Language Processing  
Pharos University in Alexandria
