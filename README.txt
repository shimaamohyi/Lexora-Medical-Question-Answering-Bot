# LEXORA – Medical Question-Answering Bot

**AI407 – Natural Language Processing**  


---

## 1. Project Overview

Lexora is a Medical Question-Answering Bot developed using Natural Language Processing techniques and the MedQuAD dataset.

The system receives a medical question, identifies its question type, and retrieves a relevant answer from the dataset.

The project explores traditional text representation, word embeddings, text classification, similarity measures, and information retrieval.

The system is designed for educational and informational purposes only. It does not provide medical diagnosis or replace professional medical advice.

## 2. Team Members

- Shimaa Mohyi Gaber – Team Leader
- Nourhan Khalid Elfakhrany
- Mariam Wael Mohamed Gamaleldin
- Nour Fathallah Khalil

## 3. Topics Covered

- Text Representation: Bag of Words and TF-IDF.
- Word Embeddings: Word2Vec and FastText.
- Text Classification: Naive Bayes and Logistic Regression.
- Similarity Measures: Cosine Similarity and Jaccard Similarity.
- Information Retrieval and Medical Question Answering.
- Experimental Evaluation and Error Analysis.

## 4. Dataset

**Dataset:** MedQuAD (Medical Question Answering Dataset).

**Source:** [MedQuAD on Hugging Face](https://huggingface.co/datasets/lavita/MedQuAD)

The dataset contains medical questions and answers collected from trusted NIH sources.

The project includes data inspection, cleaning, duplicate removal, preprocessing, and leakage-aware Train, Validation, and Test splitting.

The raw dataset and processed data files are available through the shared Google Drive folder.

## 5. Environment Setup

**Environment:**
- Google Colab
- Python
- Jupyter Notebooks

**Main libraries:**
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

## 6. Notebook Execution Order

Run the notebooks in the following order:

1. **01 – Data and Preprocessing:** Dataset loading, inspection, cleaning, preprocessing, and data splitting.
2. **02 – Representations and Embeddings:** Bag of Words, TF-IDF, Word2Vec, and FastText.
3. **03 – Models and Experiments:** Question-type classification, model training, evaluation, and experiments.
4. **04 – Error Analysis:** Classification and retrieval error analysis and evaluation examples.
5. **05 – Interactive Medical QA Demo:** Interactive Gradio demonstration of the system.

All notebooks should be executed from top to bottom in Google Colab.

## 7. Best Results and Evaluation

The project evaluates classification and retrieval using task-appropriate metrics.

**Best reported classification result:**
- Model: Logistic Regression
- Representation: TF-IDF Unigram
- Test Macro-F1: 99.82%

**Retrieval evaluation metrics:**
- Hit@1
- Hit@5
- Mean Reciprocal Rank (MRR)

Detailed results, comparisons, confusion matrices, and error analysis are available in the results directory and Google Drive.

## 8. How to Run the Demo

1. Open the Interactive Demo Notebook.
2. Run the notebook setup and artifact-loading cells.
3. Launch the Gradio interface.
4. Enter a medical question.
5. Review the retrieved answer.

The demo retrieves answers from the MedQuAD dataset.

**Medical Disclaimer:**  
Lexora is an educational prototype. It is not a medical professional, does not diagnose conditions, and should not be used as a substitute for consultation with qualified healthcare professionals.

## 9. Project Resources

### Main Google Drive

[Open Complete Project Google Drive](https://drive.google.com/drive/folders/1RXJB-Ruh9xSUMrVw4wcN0CYayEFenAHm?usp=sharing)

### Dataset

[Open Dataset Folder](https://drive.google.com/drive/folders/1Y0VyEjAAXYTLFWxo8RKNLLyI-bBITjoo)

### Trained Models & Artifacts

[Open Models and Artifacts](https://drive.google.com/drive/folders/18RCB9ZFB39QEM-XHdT-15lZASeQkadV1)

### Text Representations

[Open Text Representations](https://drive.google.com/drive/folders/17OdW1KYktuYR_ORcqnBQT1fMzv3IWkfO)

### Experimental Results

[Open Experimental Results](https://drive.google.com/drive/folders/1fChloU8IIZcsR49_dF-raFVROaKqc-pE)

### Google Colab Notebooks

- [Main Project Notebook](https://colab.research.google.com/drive/1yjKnOMqO1SyH6_e-KNvgZWys8qmuLm0j?usp=sharing)
- [Interactive Demo Notebook](https://colab.research.google.com/drive/1YOQ_GuBh8ZkucsuumHJER8E3v1Tb-FQn?usp=sharing)

### Final Project Deliverables

- [Technical Report](https://drive.google.com/drive/folders/1LmLsE7LEieciWumbETn-YjDDr7TCgroD)
- [Final Presentation](https://drive.google.com/drive/folders/1cq-n_kIuuTgoYhBLIr2tevmwt7wmwhMZ)
- [Demo Video](https://drive.google.com/drive/folders/1BJK-LOz-r6RTU8g0sVAeBaLS6IFEEaAH)

For additional resource details, refer to [links.txt](links.txt).

## 10. Credits and References

- [MedQuAD Dataset – Hugging Face](https://huggingface.co/datasets/lavita/MedQuAD)
- [National Institutes of Health (NIH)](https://www.nih.gov/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Gensim Documentation](https://radimrehurek.com/gensim/)
- [Gradio Documentation](https://www.gradio.app/docs)

External datasets, libraries, and resources are acknowledged for academic and educational use.

---

**LEXORA – Medical Question-Answering Bot**  
AI407 – Natural Language Processing  
