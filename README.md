🌸 Iris Dataset Analysis

This project performs **Exploratory Data Analysis (EDA)** and **visualizations** on the famous **Iris dataset** using **Seaborn** and **Matplotlib**.

📂 Project Structure

Iris-Dataset-Analysis/
│── Iris dataset.ipynb   # Jupyter Notebook with all analysis & visualizations
│── README.md            # Project documentation
│── requirements.txt     # Required libraries

```
📊 Dataset Description

The **Iris dataset** is a classic dataset in machine learning and statistics.
It contains **150 samples** of iris flowers from **3 species**: *Setosa, Versicolor, Virginica*.

Features:

* `sepal_length` 🌱
* `sepal_width` 🌱
* `petal_length` 🌸
* `petal_width` 🌸
* `species` (target label)

🔍 Analysis Performed

1. **Data Inspection**
   * Checked for missing values (none found ✅).
2. **Univariate Analysis**
   * Distribution plots (`histplot`) for each feature.
   * Boxplots to detect spread & outliers.
   * Violin plots for feature distribution across species.
3. **Bivariate Analysis**
   * Scatter plots:
     * *Sepal Length vs Sepal Width*
     * *Petal Length vs Petal Width*
   * Colored by species for pattern recognition.
4. **Multivariate Analysis**
   * Pairplot (`sns.pairplot`) to visualize relationships between all features.
   * Correlation Heatmap to observe linear relationships.

📈 Visualizations Included

* Histograms with KDE
* Boxplots & Violin plots
* Scatter plots (with hue for species)
* Pairplot of all features
* Correlation heatmap

🛠️ Technologies Used

* **Python**
* **Pandas** – data handling
* **Matplotlib** – plotting
* **Seaborn** – advanced visualizations

🚀 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/abdullahq-mlworks/Iris-Dataset-Analysis.git
   cd Iris-Dataset-Analysis
   ```
2. Install required libraries:

   ```bash
   pip install pandas matplotlib seaborn
   ```
3. Run Jupyter Notebook:

   ```bash
   jupyter notebook "Iris dataset.ipynb"
   ```

📌 Insights

* **Petal features** (length & width) clearly separate the three species.
* **Sepal features** show some overlap, making them less effective alone for classification.
* Strong positive correlation between **petal length & petal width**.