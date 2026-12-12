LEXORA – MEDICAL QUESTION-ANSWERING BOT
AI407 – NATURAL LANGUAGE PROCESSING

==================================================

1. PROJECT OVERVIEW

Lexora is a Medical Question-Answering Bot developed using Natural Language Processing techniques and the MedQuAD dataset.

The system receives a medical question, identifies its question type, and retrieves a relevant answer from the dataset.

The project explores traditional text representation, word embeddings, text classification, similarity measures, and information retrieval.

The system is designed for educational and informational purposes only. It does not provide medical diagnosis or replace professional medical advice.

2. TEAM MEMBERS

- Shimaa Mohyi Gaber – Team Leader
- Nourhan Khalid Elfakhrany
- Mariam Wael Mohamed Gamaleldin
- Nour Fathallah Khalil

3. TOPICS COVERED

- Text Representation: Bag of Words and TF-IDF.
- Word Embeddings: Word2Vec and FastText.
- Text Classification: Naive Bayes and Logistic Regression.
- Similarity Measures: Cosine Similarity and Jaccard Similarity.
- Information Retrieval and Medical Question Answering.
- Experimental Evaluation and Error Analysis.

4. DATASET

Dataset: MedQuAD (Medical Question Answering Dataset).

Source: Hugging Face – lavita/MedQuAD.

The dataset contains medical questions and answers collected from trusted NIH sources.

The project includes data inspection, cleaning, duplicate removal, preprocessing, and leakage-aware Train, Validation, and Test splitting.

The raw dataset and processed data files are available through the shared Google Drive folder and are not stored directly in this repository.

5. ENVIRONMENT SETUP

Environment:
- Google Colab
- Python
- Jupyter Notebooks

Required libraries and tools include:
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- nltk
- gensim
- gradio

Open the project notebooks in Google Colab and execute the setup/import cells before running the experiments.

Use the notebook installation cells for the required dependencies and configurations.

6. NOTEBOOK EXECUTION ORDER

Run the notebooks in the following order:

1. 01 – Data and Preprocessing
   Dataset loading, inspection, cleaning, preprocessing, and data splitting.

2. 02 – Representations and Embeddings
   Bag of Words, TF-IDF, Word2Vec, and FastText.

3. 03 – Models and Experiments
   Question-type classification, model training, evaluation, and experiments.

4. 04 – Error Analysis
   Classification and retrieval error analysis and evaluation examples.

5. 05 – Interactive Medical QA Demo
   Interactive Gradio demonstration of the system.

All notebooks should be executed from top to bottom in Google Colab.

7. BEST RESULTS AND EVALUATION

The project evaluates classification and retrieval using task-appropriate metrics.

Best reported classification result:
- Logistic Regression with TF-IDF Unigram.
- Test Macro-F1: 99.82%.

Retrieval evaluation includes:
- Hit@1
- Hit@5
- Mean Reciprocal Rank (MRR)

The detailed results, comparisons, confusion matrices, and error analysis are available in the results directory and Google Drive.

8. HOW TO RUN THE DEMO

1. Open the Interactive Demo Notebook (05).
2. Run the notebook setup and artifact-loading cells.
3. Launch the Gradio interface.
4. Enter a medical question.
5. Review the retrieved answer.

The demo retrieves answers from the MedQuAD dataset.

Medical Disclaimer:
Lexora is an educational prototype. It is not a medical professional, does not diagnose conditions, and should not be used as a substitute for consultation with qualified healthcare professionals.

9. PROJECT RESOURCES

Main Google Drive:
https://drive.google.com/drive/folders/1RXJB-Ruh9xSUMrVw4wcN0CYayEFenAHm?usp=sharing

Project Notebook:
https://colab.research.google.com/drive/1yjKnOMqO1SyH6_e-KNvgZWys8qmuLm0j?usp=sharing

Interactive Demo Notebook:
https://colab.research.google.com/drive/1YOQ_GuBh8ZkucsuumHJER8E3v1Tb-FQn?usp=sharing

For additional dataset, model, representation, result, report, and presentation links, refer to links.txt.

10. CREDITS AND REFERENCES

- MedQuAD Dataset – lavita/MedQuAD on Hugging Face.
- National Institutes of Health (NIH) medical information sources.
- Scikit-learn documentation.
- Gensim documentation.
- Gradio documentation.

External datasets, libraries, and resources are acknowledged for academic and educational use.

==================================================

LEXORA – MEDICAL QUESTION-ANSWERING BOT
AI407 – NATURAL LANGUAGE PROCESSING
