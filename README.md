Facial Expression Recognition on FER2013

This project explores facial expression recognition using the publicly available FER2013 dataset, focusing on both model training and the visualization of learned features.
The work includes building a CNN-based model for classification as well as analyzing feature distributions using t-SNE.

⚠️ Dataset not included in this repository. Please download FER2013 from Kaggle: https://www.kaggle.com/datasets/msambare/fer2013
-----------------------------------------------------------------------
Project Structure
facial-expression-ml/

facial_expression_training.ipynb → Main notebook for model training and evaluation

fer2013_visualization_tsne.ipynb → Notebook for feature visualization using t-SNE

requirements.txt → Dependencies

README.md → Project overview
-----------------------------------------------------------------------
Features

->Data preprocessing and cleaning for FER2013
->CNN-based training pipeline for facial emotion classification
->Performance evaluation using accuracy metrics
->Visualization of feature embeddings with t-SNE
->Modular notebooks for reproducibility

-----------------------------------------------------------------------
Getting Started

Step 1: Clone the repository
git clone https://github.com/
<your-username>/facial-expression-ml.git
cd facial-expression-ml

Step 2: Install dependencies
pip install -r requirements.txt

Step 3: Download the dataset
Get FER2013 from Kaggle.
Place the dataset inside a folder called “data” at the project root.

Step 4: Run notebooks
facial_expression_training.ipynb → train and evaluate CNN models
fer2013_visualization_tsne.ipynb → visualize feature embeddings
------------------------------------------------------------------------
Results:-

->CNN achieved strong accuracy improvements over baseline classifiers
->Visualization shows meaningful clustering of emotions with t-SNE
->Demonstrates value of dimensionality reduction for interpretability
------------------------------------------------------------------------
Tech Stack:-

Python 3.10+
PyTorch / TensorFlow
NumPy, Pandas, Matplotlib, Seaborn, scikit-learn
------------------------------------------------------------------------
Notes:-

Dataset not included due to size — download separately from Kaggle.
Checkpoints and intermediate files are excluded for storage reasons.
------------------------------------------------------------------------
License:-

This is an independent project created for educational and portfolio purposes