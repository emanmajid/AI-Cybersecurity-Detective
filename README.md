# AI Cybersecurity Detective
### Supervised Machine Learning for Bot Traffic Classification

A machine learning project that investigates network-flow records and classifies traffic as **BENIGN** or **Bot** using supervised learning techniques.

---

## Project Overview

Cybersecurity systems must distinguish legitimate network activity from potentially malicious behaviour. Machine learning offers a way to identify patterns in network traffic using labelled examples.

This project explores supervised machine learning for binary network-traffic classification using a selected portion of the CICIDS2017 dataset.

Two classification algorithms, Random Forest and Logistic Regression, are trained and evaluated against a majority-class baseline. The project also investigates feature importance and examines the effect of removing the Destination Port feature.

**Project type:** Academic AI / Machine Learning project  
**Domain:** Cybersecurity — Network Intrusion Detection  
**Task:** Binary classification  
**Dataset:** CICIDS2017 — Friday-WorkingHours-Morning  
**Models:** Random Forest and Logistic Regression

## Objectives

- Investigate and prepare labelled network-flow data for machine learning.
- Identify and handle missing values, infinite values, duplicate records, and constant features.
- Train and compare two supervised classification models.
- Evaluate performance using metrics suitable for an imbalanced classification problem.
- Investigate feature importance and the influence of Destination Port.
- Examine the limitations of dataset-based intrusion-detection experiments.

## Dataset

The project uses the Friday morning traffic file from **CICIDS2017**, developed by the Canadian Institute for Cybersecurity at the University of New Brunswick.

The selected CSV file is:

`Friday-WorkingHours-Morning.pcap_ISCX.csv`

The dataset contains labelled network-flow records. Each row represents a network flow, with features summarizing characteristics of the packets associated with that flow.

The original dataset contains multiple traffic categories. This project focuses specifically on the **BENIGN** and **Bot** labels in the selected file.

**Dataset sources:**
- [Canadian Institute for Cybersecurity — CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)
- [Hugging Face dataset mirror](https://huggingface.co/datasets/c01dsnap/CIC-IDS2017)

## Methodology

The project follows these main stages:

1. **Data investigation:** Examine dataset dimensions, label distribution, missing values, infinite values, duplicates, and constant features.
2. **Data cleaning:** Remove duplicate records, replace infinite values with missing values, and remove constant features.
3. **Train/test split:** Divide the data into training and testing sets using an 80:20 stratified split.
4. **Preprocessing:** Apply median imputation. Standardize features for Logistic Regression.
5. **Model training:** Train Random Forest and Logistic Regression classifiers using class weighting to account for class imbalance.
6. **Evaluation:** Compare model performance using multiple classification metrics.
7. **Feature analysis:** Examine feature importance and perform an ablation experiment by removing Destination Port.

### Models

| Model | Configuration |
|---|---|
| Random Forest | 200 trees, balanced subsample class weighting |
| Logistic Regression | Balanced class weighting, maximum 2,000 iterations |
| Majority-class baseline | Predicts every test record as BENIGN |

The preprocessing steps are implemented within machine-learning pipelines to ensure that imputation and scaling are fitted using training data.

## Results

The final test-set results are summarized below. Bot is treated as the positive class.

| Model | Accuracy | Precision | Recall | F1-score | Average Precision |
|---|---:|---:|---:|---:|---:|
| Majority baseline | 0.9894 | 0.0000 | 0.0000 | 0.0000 | N/A |
| Logistic Regression | 0.9546 | 0.1886 | 0.9923 | 0.3170 | 0.4481 |
| Random Forest | **0.9995** | **0.9947** | 0.9591 | **0.9766** | **0.9981** |
| Random Forest without Destination Port | 0.9994 | 0.9894 | 0.9565 | 0.9727 | 0.9945 |

Random Forest achieved the strongest overall balance of precision, recall, and F1-score. Logistic Regression achieved higher recall but generated substantially more false positives.

The majority-class baseline illustrates why accuracy alone can be misleading when the dataset is highly imbalanced: it achieved 98.94% accuracy while detecting none of the Bot records.
### Confusion Matrix

![Random Forest Confusion Matrix](images/confusion_matrix.png)

### Experimental Workflow

![Experimental Workflow](images/architecture.png)
### Feature Importance and Ablation

Destination Port was the most important feature in the trained Random Forest model, with an importance score of approximately 0.1839.

Removing this feature resulted in a small reduction in performance:

- Average Precision: 0.9981 to 0.9945
- F1-score: 0.9766 to 0.9727

This experiment investigates the model's dependence on Destination Port within this dataset. It does not establish that a particular port universally indicates malicious traffic.

## Project Scope and Limitations

This project is an **offline, dataset-based classification experiment**. It processes existing network-flow records rather than capturing live network traffic.

The system is limited to distinguishing BENIGN and Bot-labelled records in the selected Friday morning CICIDS2017 file. It does not currently provide live monitoring, real-time alerts, automated blocking, or detection of all attack categories.

Other limitations include:

- The dataset represents a controlled environment from 2017.
- Training and testing records originate from the same selected file.
- Evaluation on independent datasets and different network environments has not been performed.
- High benchmark performance does not guarantee real-world detection performance.

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Repository Structure

```text
AI-Cybersecurity-Detective/
│
├── AI_Cybersecurity_Detective.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── images/
    ├── architecture.png
    └── confusion_matrix.png
```

## Getting Started

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/AI-Cybersecurity-Detective.git
```

2. Navigate to the project directory:

```bash
cd AI-Cybersecurity-Detective
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Obtain the dataset file from one of the dataset sources listed above.

5. Open the notebook in Jupyter or Google Colab and follow the instructions to load the dataset and execute the experiments.

*Note: The notebook's dataset-loading instructions and dependency file will be finalized as part of the repository setup.*

## Author

**Eman Fatima Binte Majid**  
BS Computer Science  
Department of Computer Science  
Bahria University, Islamabad, Pakistan

## Acknowledgements

The author acknowledges the Canadian Institute for Cybersecurity at the University of New Brunswick for providing the CICIDS2017 dataset and the researchers whose work contributed to the development of network intrusion-detection research.

## References

1. I. Sharafaldin, A. H. Lashkari, and A. A. Ghorbani, "Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization," *International Conference on Information Systems Security and Privacy*, 2018.
2. F. Pedregosa et al., "Scikit-learn: Machine Learning in Python," *Journal of Machine Learning Research*, vol. 12, pp. 2825–2830, 2011.
3. L. Breiman, "Random Forests," *Machine Learning*, vol. 45, pp. 5–32, 2001.
