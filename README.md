# Tutorial 9 — Machine learning

Practice for lecture 9: train a small classifier with **scikit-learn** on the Palmer Penguins dataset (basis for **PS9**).

**Colab from GitHub:** use **Ctrl+click** / **⌘+click** (or middle-click) so Colab opens in a new tab.

- <a href="https://colab.research.google.com/github/TelHai-python-Odyssey-CS-2027/tutorial9/blob/main/machine_learning.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> `machine_learning.ipynb`

## Order in class

1. Load `penguins.csv` into a DataFrame.
2. Choose **two input features** and the target `sex`.
3. Scale features with `MinMaxScaler`.
4. Train a model, save it as `.joblib`, and write `config.yaml` (`path` + `features`).

## New ideas to introduce briefly

`train_test_split` · `MinMaxScaler` · a classifier from `sklearn` · `joblib.dump` · `config.yaml`

## Colab tips

- Write your answer in the empty code cell below each task; run with **Shift+Enter**.
- Files you save appear in the **Files** panel on the left.
- **File ▸ Save a copy in GitHub** saves the notebook to a repository — you will use the same flow in **PS9**.

No commit is required for the tutorial itself (PS9 is the submission).

## Autograder

After you save `config.yaml` and a `.joblib` model, Classroom grades accuracy on a hidden penguins test set (exactly **two** features, accuracy **> 0.8**).
