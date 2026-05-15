# Online Recruitment Fraud Detection Using Deep Learning Approaches

## Overview
This project is an academic major project developed to detect fraudulent online job postings using deep learning and natural language processing (NLP) techniques.

The system analyzes recruitment/job posting data and predicts whether a job post is genuine or fraudulent.

---

## Objectives
- Detect fake online job postings
- Reduce recruitment fraud
- Improve online job portal security
- Apply deep learning techniques for text classification

---

## Features
- Data preprocessing and cleaning
- Fraud job prediction
- NLP-based text analysis
- Deep learning classification model
- User-friendly prediction interface
- Performance evaluation using accuracy metrics

---

## Technologies Used
- Python
- TensorFlow / Keras
- Scikit-learn
- Pandas
- NumPy
- Flask
- NLP Techniques
- BERT
- RoBERTa
- CNN2D

---
## Data Collection Process

The dataset used for Online Recruitment Fraud (ORF) detection is compiled from three different sources:
- Fake Job Posting Dataset
- Pakistan Job Posting Dataset
- US Job Posting Dataset
These dataset are available in kaggle

These datasets contain both legitimate and fraudulent job postings collected from online recruitment platforms and publicly available repositories. Each record generally includes details such as:
- Job title
- Company profile
- Job description
- Location
- Employment type
- Required qualifications
- Salary information
- Recruitment-related attributes

Initially, all datasets are gathered and merged into a single unified dataset representing diverse recruitment postings from multiple regions.

During preprocessing, duplicate records and incomplete entries are identified and removed to improve dataset quality and consistency. The textual information is then cleaned by removing:
- Irrelevant characters
- Special symbols
- HTML tags
- Formatting inconsistencies
- Missing or noisy data

After cleaning, the dataset is transformed into a structured format suitable for analysis and machine learning tasks.

Finally, transformer-based models such as BERT and RoBERTa are used for feature extraction. These models convert textual job descriptions into contextual numerical embeddings, which are then used for classification and fraud detection.
---


## Algorithms Used

### 1. BERT + Actual Data
This algorithm applies BERT to convert raw job postings into numerical vectors by leveraging its deep bidirectional contextual understanding. By processing actual dataset samples without oversampling, BERT captures genuine linguistic patterns and features in job descriptions, helping identify indicators of fraudulent recruitment postings effectively.

### 2. RoBERTa + Actual Data
RoBERTa enhances the BERT architecture using optimized pre-training techniques and larger training datasets to encode job-related information. It provides deeper contextual representations and improves fraud detection accuracy on actual data. RoBERTa effectively identifies subtle linguistic cues associated with deceptive or fraudulent job postings.

### 3. BERT + SMOBD SMOTE
This approach combines BERT embeddings with SMOBD SMOTE to address class imbalance in the dataset by oversampling minority-class samples. The integration improves detection performance for underrepresented fraudulent postings and enables the model to learn distinguishing fraud patterns more effectively.

### 4. RoBERTa + SMOBD SMOTE
This method integrates RoBERTa with SMOBD SMOTE balancing techniques. RoBERTa provides robust contextual feature extraction, while SMOTE improves class distribution. The combination enhances model resilience against imbalanced datasets and improves the detection of nuanced fraudulent recruitment patterns.

### 5. Extension BERT + SMOBD SMOTE + CNN2D
This extended approach combines BERT embeddings, SMOBD SMOTE balancing, and CNN2D classification layers. CNN2D improves spatial feature extraction and pattern recognition, enhancing the model’s ability to classify fraudulent postings accurately. This hybrid model achieves higher performance and improved fraud detection accuracy.

---

## Methodology

### • Load BERT & RoBERTa Models
Pre-trained BERT and RoBERTa models are imported using the Hugging Face Transformers library. These models act as advanced text encoders for extracting contextual embeddings from job descriptions.

### • Dataset Exploration
The dataset is analyzed to understand its structure, class distribution, missing values, and overall content. This step helps identify important patterns and potential preprocessing requirements.

### • Data Visualization
Visualization libraries are used to generate charts and graphs that reveal insights, trends, relationships, and anomalies within the recruitment dataset.

### • Text Vectorization using BERT & RoBERTa
Job descriptions are tokenized and transformed into dense numerical embeddings using BERT and RoBERTa models. These embeddings are used as input for classification models.

### • Data Shuffling
The dataset is shuffled randomly to remove bias caused by input ordering and improve the generalization capability of the model during training.

### • Train-Test Split
The dataset is divided into training and testing subsets, typically using an 80:20 ratio. The training data is used for model learning, while the testing data evaluates model performance.

### • Model Generation
Multiple deep learning models are developed and evaluated:
- BERT + Actual Data
- RoBERTa + Actual Data
- BERT + SMOBD SMOTE
- RoBERTa + SMOBD SMOTE
- Extension BERT + SMOBD SMOTE + CNN2D

Performance metrics such as accuracy, precision, recall, and F1-score are calculated for comparison.

### • Admin Login
An admin authentication module is implemented to allow secure access to the application.

### • Predict Fraud Job
Users can upload or enter job posting details into the application, and the trained model predicts whether the job posting is genuine or fraudulent.

### • Logout
Users and administrators can securely logout after completing their activities within the application.


## Results
The proposed system achieves effective performance in identifying fraudulent online job postings with improved accuracy using advanced deep learning approaches.

---

## Future Enhancements
- Real-time fraud detection
- Cloud deployment
- Integration with online job portals
- Improved NLP models
- Streamlit/Web deployment
- Mobile application support



## Author

**Akshitha Goud**

Academic Major Project

---

## License

This project is developed for educational and academic purposes.
