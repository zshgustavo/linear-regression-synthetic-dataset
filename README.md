# linear-regression-synthetic-dataset

Jupyter notebook that builds a small synthetic dataset and fits a scikit-learn linear regression model.

The notebook `linear_regression_w_sklearn.ipynb` does the following:

1. Generates 100 samples of a single feature `X` uniformly in `[0, 10]`.
2. Builds a target `y = 2X + 1 + noise`, with Gaussian noise (standard deviation 2) and a fixed random seed (`0`) so results are reproducible.
3. Splits the data into an 80/20 train/test set (`random_state=42`).
4. Fits `sklearn.linear_model.LinearRegression`.
5. Reports Mean Squared Error and R-squared on the test set.
6. Plots actual test points against the predicted regression line.

## Requirements

- Python 3
- Packages listed in `requirements.txt`: `numpy`, `pandas`, `scikit-learn`, and `matplotlib`

`pandas` is listed for a local environment even though the current notebook does not import it.

## How to run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook linear_regression_w_sklearn.ipynb
```

You can also open the notebook in Visual Studio Code or Google Colab (the notebook already has Colab metadata) and run all cells in order.

The notebook cells do not persist prior outputs, so the plot and metrics appear after you execute the cells locally.
