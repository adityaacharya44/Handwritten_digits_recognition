# PRCP-1002: Handwritten Digits Recognition

A machine-learning project that classifies handwritten digit images (0–9) using the **MNIST** dataset. The project is implemented in a single Jupyter Notebook and compares traditional machine-learning classifiers with a Convolutional Neural Network (CNN).

## Project objectives

- Explore and understand the MNIST image dataset.
- Perform data-quality checks and exploratory data analysis (EDA).
- Prepare training, validation, and test data without using the test set for model selection.
- Train and compare multiple classification models.
- Evaluate performance using accuracy, precision, recall, weighted F1-score, and confusion matrices.
- Inspect misclassified examples and demonstrate prediction on an individual image.

## Models included

1. Logistic Regression — baseline linear classifier.
2. K-Nearest Neighbors (KNN) — with hyperparameter search.
3. Random Forest — with randomized hyperparameter search.
4. Support Vector Machine (SVM) with an RBF kernel.
5. Convolutional Neural Network (CNN).

The notebook selects a model using validation weighted F1-score and then evaluates the selected model on the held-out MNIST test set. Some model searches and SVM training use stratified subsets to keep computation practical; see the notebook for the exact methodology.

## Dataset

The project uses **MNIST**, a dataset of 28 × 28 grayscale images of handwritten digits. The notebook loads the dataset directly through TensorFlow/Keras, so you do not need to download or place a separate CSV or image folder in this repository.

```python
from tensorflow.keras.datasets import mnist
(x_train, y_train), (x_test, y_test) = mnist.load_data()
```

On the first run, Keras downloads and caches the dataset. An internet connection is required for that initial download.

## Repository structure

```text
PRCP_1002_Handwritten_Digits_Recognition/
├── digit_recognition_project_2.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Setup and run

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repository-name>.git
cd <your-repository-name>
```

### 2. Create and activate a virtual environment (recommended)

**Windows PowerShell:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, you can use Command Prompt instead:

```bat
.venv\Scripts\activate.bat
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `digit_recognition_project_2.ipynb` and run the cells from top to bottom.

## Requirements

- Python 3.10–3.12 recommended.
- TensorFlow/Keras, NumPy, Pandas, Matplotlib, Seaborn, scikit-learn, and Jupyter.
- A computer with sufficient RAM. CNN training and hyperparameter searches may take time. A GPU is optional; the notebook can run on CPU, but training may be slower.

Install the packages using `requirements.txt` rather than installing them individually.

## Outputs

When executed, the notebook displays EDA visualizations, model evaluation tables, classification reports, confusion matrices, CNN learning curves, and a misclassification review. It also saves the selected trained model under an `artifacts/` directory created during execution.

**Note:** Model scores are intentionally not hard-coded in this README. They are produced by running the notebook in your environment.

## Reproducibility

The notebook sets a random seed to improve reproducibility. Exact results and execution time can still vary with library versions, hardware, and computational settings.

## Author

**Your Name**  
Computer Science and Engineering Student

> Before publishing, replace **Your Name** with your name and add any course/institution details you want to show.

## License

No license is currently specified. Add a license file if you want to define how others may use, modify, and distribute this project.
