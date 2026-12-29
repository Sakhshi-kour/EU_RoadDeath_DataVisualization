
# Exercise 7 — Testing Different Visualization Tools and Libraries

## 1. Objective

The objective of this exercise was to test different visualization tools and libraries using the European road safety datasets for the 27 EU countries (2010–2024).

The aim was to compare different ways of presenting road safety information, explore alternative chart designs, and identify the most suitable tools for communicating the findings of the project.

The tests focused on:

- Road deaths.
- Progress towards the 2030 road safety reduction target.
- Road deaths per million inhabitants.
- The relationship between car ownership and road deaths.

## 2. Tools Tested

### 2.1 Matplotlib

Matplotlib was used to create the main project charts:

- EU road deaths compared with the benchmark pathways towards the 2030 reduction target.
- Country-level progress towards the 2030 road death reduction target.
- Heatmap of road deaths per million inhabitants across EU countries (2010–2024).
- Scatter plot comparing passenger cars per 1,000 inhabitants with road deaths per million inhabitants (2024).

### 2.2 Plotly

Plotly was tested using the same road safety data to create:

- Interactive scatter plot comparing passenger cars per 1,000 inhabitants with road deaths per million inhabitants (2024).

Plotly allows users to interact with the chart and explore individual data points, making it useful for examining relationships within the dataset.

### 2.3 Datawrapper

Datawrapper was tested using the prepared road safety datasets to create:

**Line chart:**
- EU road deaths compared with the benchmark pathways towards the 2030 road safety reduction target.

**Scatter plot:**
- Passenger cars per 1,000 inhabitants compared with road deaths per million inhabitants across EU countries in 2024.

Datawrapper provides an alternative online approach to creating both charts. It allowed the prepared datasets to be uploaded and visualized through its chart editor without writing Python chart code.

## 3. Comparison of Visualization Tools

### Matplotlib

Matplotlib provides detailed control over chart design, formatting, axes, colours and annotations. It was suitable for creating the main project charts and producing static visualizations for the final report.

### Plotly

Plotly offered interactive visualization capabilities. Its scatter plot allowed users to explore the relationship between car ownership and road deaths interactively, making it useful for examining individual observations.

### Datawrapper

Datawrapper provides a straightforward online approach to creating both line and scatter charts.

The line chart offered an alternative presentation of actual EU road deaths against the benchmark pathways, while the scatter plot allowed the relationship between car ownership and road death rates to be explored.

The tested scatter plot did not display country labels directly beside the data points, making it more difficult to identify individual countries from the static chart.

### Summary of the comparison

| Feature | Matplotlib | Plotly | Datawrapper |
|---|---|---|---|
| Type | Python library | Python library | Online visualization platform |
| Static charts | Yes | Yes | Yes |
| Interactive charts | Limited | Yes | Yes |
| Design customization | High | High | Editor-based |
| Python coding required | Yes | Yes | No |
| Main use in this project | Main project charts | Interactive scatter plot | Alternative line and scatter charts |

Matplotlib and Plotly are Python visualization libraries, whereas Datawrapper is an online data visualization platform.

## 4. Conclusion

Testing these tools demonstrated that the same road safety datasets can be presented through different visualization approaches.

Matplotlib was selected for the main project charts because it offered flexibility and control over the presentation of the results.

Plotly provided an interactive alternative for the car ownership and road death comparison.

Datawrapper was also tested with both a line chart and a scatter plot, providing alternative ways to communicate the project's findings.

Each tool offered different advantages. Comparing their results helped identify suitable visualization approaches for presenting the project's findings clearly and effectively.

## 5. Evidence and Files

The following files provide evidence of the visualization tools tested during this exercise.

| Evidence | File location |
|---|---|
| Python notebook code | `EU_RoadDeaths_Data_Visualization.ipynb` |
| Matplotlib charts | `visualisation/` |
| Plotly chart | `visualisation/chart4_cars_vs_deaths.html` |
| Datawrapper | `visualisation/datawrapper` |
