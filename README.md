# Task 2: Data Visualization (Iris Dataset)

Synent Technologies Data Science Internship, Basic Level, Task 2
Author: Gözde Dilek Sak

## Problem Statement

Numbers in a table are hard to read, while a good chart shows patterns at a glance. The goal of this project is to **visualize the patterns in the Iris dataset and compare its features** by creating:

1. A bar chart
2. A histogram
3. A scatter plot
4. A comparison of the features

**Output:** clear and meaningful visualizations, each with a title, labeled axes and a short interpretation.

## Dataset Details

- **Name:** Iris flower dataset (introduced by R. A. Fisher in 1936, also available in the UCI Machine Learning Repository and on Kaggle)
- **Source in this project:** loaded with `seaborn.load_dataset("iris")` and saved as `iris.csv`
- **Size:** 150 rows and 5 columns
- **Balance:** 3 species with 50 flowers each (setosa, versicolor, virginica)
- **Quality:** no missing values. The data contains 1 duplicate row, a known property of the standard dataset. Since this task focuses on visualization, the standard 150 samples were kept unchanged.

| Column | Description | Type |
|---|---|---|
| sepal_length | Length of the sepal (outer leaf) in cm | float64 |
| sepal_width | Width of the sepal in cm | float64 |
| petal_length | Length of the petal in cm | float64 |
| petal_width | Width of the petal in cm | float64 |
| species | Species of the flower | object |

## Approach

The work was done in Google Colab with Python (pandas, matplotlib and seaborn). After loading and inspecting the data, the following charts were created, each with a title, axis labels and a legend where needed:

1. **Bar charts:** number of flowers per species, and the average of every measurement per species
2. **Histograms:** distribution of the four measurements, and petal length split by species
3. **Scatter plots:** petal length vs petal width, and sepal length vs sepal width, colored by species
4. **Feature comparison:** box plots, a correlation heatmap and a pair plot

All charts are saved in the `images` folder.

## Results

### 1. Bar charts

![Species count](images/01_species_count.png)

The dataset is perfectly balanced, with 50 flowers per species, so comparisons between species are fair.

![Average measurements by species](images/02_mean_by_species.png)

| species | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| setosa | 5.01 | 3.43 | 1.46 | 0.25 |
| versicolor | 5.94 | 2.77 | 4.26 | 1.33 |
| virginica | 6.59 | 2.97 | 5.55 | 2.03 |

Petal size grows clearly from setosa to versicolor to virginica. Setosa has the widest sepals although it has the smallest petals.

### 2. Histograms

![Histograms](images/03_histograms.png)

- `sepal_width` has a clear bell-shaped distribution around 3 cm.
- `sepal_length` is spread widely with no single clear peak.
- `petal_length` and `petal_width` show two separate groups of values.

![Petal length by species](images/04_petal_length_by_species.png)

The two groups are explained by the species: setosa has very short petals (about 1 to 2 cm) and does not overlap with the others, while versicolor and virginica overlap only between roughly 4.5 and 5.1 cm.

### 3. Scatter plots

![Scatter plots](images/05_scatter_plots.png)

- **Petal length vs petal width:** setosa is completely separate. Versicolor and virginica form two neighboring groups with only a small overlap. The relationship is almost linear.
- **Sepal length vs sepal width:** setosa is mostly separate, but versicolor and virginica overlap a lot.

### 4. Feature comparison

![Box plots](images/06_boxplots.png)

For `petal_length` and `petal_width` the boxes of the three species hardly overlap. For `sepal_width` they overlap heavily.

![Correlation heatmap](images/07_correlation_heatmap.png)

- `petal_length` and `petal_width` are very strongly correlated (0.96).
- `sepal_length` correlates strongly with `petal_length` (0.87) and `petal_width` (0.82).
- `sepal_width` is the only measurement with negative correlations (-0.12, -0.43 and -0.37).

![Pair plot](images/08_pairplot.png)

The pair plot shows all pairs of measurements at once and confirms the findings above.

## Key Insights

- The three species are equally represented (50 each).
- **Petal length and petal width are the most useful features** for telling the species apart, and they are very strongly correlated with each other.
- **Setosa is the easiest species to identify.** Versicolor and virginica are close to each other and are best separated by their petal measurements.
- Sepal measurements alone are not enough to separate versicolor from virginica.

## Repository Structure

```
.
├── README.md
├── synent_task2_iris_data_visualization.ipynb   # full step-by-step notebook
├── iris.csv                                     # dataset
└── images/                                      # all saved charts (01 to 08)
```

## How to Run

1. Open `synent_task2_iris_data_visualization.ipynb` in Google Colab (or Jupyter Notebook).
2. Run all cells in order (Runtime > Run all). The dataset is loaded automatically with seaborn, so no manual upload is needed.

## Tools

Python, pandas, matplotlib, seaborn, Google Colab
