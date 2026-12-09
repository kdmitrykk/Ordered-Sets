# Neural FCA on Palmer Penguins

Course project for Ordered Sets in Data Analysis at HSE. The notebook builds a disjunctive concept lattice from the Palmer Penguins data and uses ten selected concepts as hidden neurons. The reference model scored **0.931 mean test macro-F1** over three stratified splits.

## Run the notebook

Use Python 3.12. From the repository root, run these commands in the same Python environment.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab notebooks/Neural_FCA_Penguins.ipynb
```

In JupyterLab, select **Run All Cells**. The notebook loads the data from the CRAN package `palmerpenguins`. 

## Files

- [Notebook](notebooks/Neural_FCA_Penguins.ipynb) runs the full experiment.
- [Raw data](data/penguins_raw.csv) contains the original Palmer Penguins table.
- [Binary data](data/penguins_binary.csv) contains 13 binary features for all penguins. The cutoffs were fitted on the training portion of the first split.
- [Selected concepts](outputs/concepts.csv) lists the concepts used in the reference network.
- [Penguin 1](outputs/penguin_1_path.csv) traces a correct Adélie prediction.
- [Penguin 37](outputs/penguin_37_path.csv) traces an Adélie misclassified as Chinstrap.
- [Report](reports/report.pdf) and [presentation](reports/presentation.pdf) describe the experiments and results.

[Dataset](https://allisonhorst.github.io/palmerpenguins/) 
[Assignment](https://github.com/MariiaZueva/neuralFCA)
