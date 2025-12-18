Assignment 1 — Wine Quality classification
Files included:
- assignment1_wine.ipynb
- README.txt
- requirements.txt

How to run:
1. Place the 'wine+quality' folder (containing 'winequality-red.csv' and/or 'winequality-white.csv')
    in the same working directory as the notebook, or adjust folder_path variable in the notebook to the dataset location.

2. Create a Python environment, or install for your interpreter.
    Example: how to create VENV using conda:
   conda create -n wine_env python=3.11.9 -y
   conda activate wine_env

3. Install required packages:
   pip install -r requirements.txt
   # OR (packages) from requirements.txt
   pip install package1 package2 etc.

4. Run the notebook:
   jupyter notebook assignment1_wine.ipynb

Notes:
- The notebook uses RandomState = 42 for reproducibility where applicable.
- The first cell loads the dataset; run it before evaluating the models. Datacheck and analysis is independent.
- Neural network cross-validation takes some time because it trains multiple models
    (approx. 1–3 minutes depending on hardware).
- The main metric used for model selection: weighted F1-score, but I sometimes compare with accuracy.