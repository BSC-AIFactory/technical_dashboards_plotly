# Token Usage Analysis

## Explore the datasets

Before running the analysis, open and inspect all three files. Compare how the data is represented and note the differences in structure, nesting, and readability:

- [CSV dataset](./datasets/agora-traces.csv): data organized into rows and columns.
- [JSON dataset](./datasets/agora-traces.json): data structured as objects and lists.
- [XML dataset](./datasets/agora-traces.xml): data organized hierarchically using tags.

The files contain the same data in different formats. Notice which fields are easiest to find in each one and how nested values, such as `tags` and input/output information, are represented.

## Run the notebook in Google Colab

1. Download the [pandas and Plotly analysis notebook](./notebooks/llm_token_usage_analysis_pandas_csv_plotly.ipynb).
2. Sign in to your Google Colab account and upload the notebook using **File > Upload notebook**.
3. Also upload [agora-traces.csv](./datasets/agora-traces.csv) to the Colab environment, in the `sample_data` folder, so it matches the path used by the notebook (`sample_data/agora-traces.csv`). If you save it elsewhere, update the path in the cell that reads the file.
4. Run the cells **one at a time and in order**. Read the notebook's instructions and explanations before moving on to each step, and check the results it produces.

The notebook is set up to use the CSV file. To reuse its queries and visualizations with the JSON or XML files, first normalize the data into a `DataFrame` with the same columns and data types as the CSV. You can flatten JSON objects with `pandas.json_normalize()` and extract fields from XML records with a parser such as `ElementTree`. Then convert dates and numeric values, calculate `total_tokens`, filter for runs that consumed tokens (`total_tokens > 0`), and expand the `tags` labels before running the rest of the analysis.

Executing all Python code cells sequentially generates four charts, as shown in the following images. To create these visualizations, Python scripts are required to clean and preprocess the datasets, as well as to generate the charts directly using Python libraries.

![](./img/01_plotly.png)

![](./img/02_plotly.png)

![](./img/03_plotly.png)

![](./img/04_plotly.png)
