# Die Another Day

An educational comparison of Gaussian Naive Bayes, logistic regression and KNN on the supplied synthetic heart disease dataset. Not intended for medical use.

## Open the work
- Read `Die_Another_Day_Report.pdf`.
- Present `Die_Another_Day_Presentation.pptx`.
- Open `Die_Another_Day_Interactive.html` in a modern browser. Keep the `die_another_day_results` folder and `Cover.png` beside it. Select a chart using the buttons.
- Open `Die_Another_Day.ipynb` in Jupyter or upload it to Google Colab. The dataset is embedded. Run all cells in order; the notebook writes charts and tables to `die_another_day_results`.

## Dependencies
Python 3, numpy, pandas, scikit-learn, plotly, IPython and Jupyter. In Colab, install any missing package using `%pip install numpy pandas scikit-learn plotly`. Interactive rendering depends on the notebook environment.

## Evaluation
The train/test split is stratified. Hyperparameters and threshold are selected using training data; metrics are reported on held-out data. The dataset is synthetic, and probabilities are not clinically validated.

The exploratory label rule uses all records, including the original test set. It is descriptive and must not be treated as independent predictive validation. Bootstrap intervals condition on the fitted model.
