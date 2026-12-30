# Chart Accessibility Report — EU Road Safety Project 
 
## 1. Objective 
 
The objective of this exercise was to check the accessibility of the visualizations created for the EU Road death Reduction project, covering the 27 EU countries from 2010 to 2024. 
 
The assessment focused on color contrast, color-blind safety, readability of chart labels and alternative text. 
 
Four main charts were reviewed. The aim was to identify accessibility issues and improve the charts so that readers with different visual abilities can understand the information. 
 
## 2. Chart 1 — EU Road Deaths and the Path to the 2030 Target 
 
### Chart 
 
![EU road deaths and the path to the 2030 target](../charts/chart1_eu_path.png) 
 
**Title:** EU road deaths and the path to the 2030 target. 
 
### Contrast assessment 
 
| Color pair | Hex codes | Contrast ratio | Result | 
|---|---|---:|---| 
| Navy line against white background | #0b3d6e / #ffffff | 11.01:1 | Pass | 
| Red dashed line against white background | #c0392b / #ffffff | 5.44:1 | Pass | 
| Grey dotted line against white background | #7f8c8d / #ffffff | 3.48:1 | Pass for chart elements | 
| Light grey 2020 highlight against white | #d3d3d3 / #ffffff | 1.50:1 | Fail | 
| Black text against white background | #000000 / #ffffff | 21:1 | Pass | 
 
**Tool:** WCAG contrast ratio calculation using the color hex values. WebAIM Contrast Checker can be used to independently verify the pairs. 
 
### Color-blind safety 
 
The chart uses navy, red and grey rather than a red-green combination. 
 
The three lines also have different visual styles: solid, dashed and dotted. The main EU deaths line additionally uses circular markers. 
 
These different line styles help distinguish the information without relying entirely on color. 
 
### Alternative text 
 
A line chart showing EU road deaths from 2010 to 2024 and two alternative benchmark pathways towards a 50% reduction by 2030. The solid navy line represents actual road deaths, the red dashed line represents the pathway based on 2019, and the grey dotted line represents the alternative pathway based on 2020. A vertical marker highlights 2020. 
 
### Longer description 
 
The chart shows that EU road deaths decreased considerably between 2010 and 2020, followed by an increase after 2020. By 2024, the number of deaths remained above the 2019-based benchmark pathway towards the 2030 reduction target. The two benchmark pathways illustrate how the choice of baseline year affects the expected reduction. 
 
### Changes made or planned 
 
The light grey 2020 highlight has insufficient contrast against the white background. 
 
**Planned fix:** Replace the light grey color with a darker grey (#767676) and retain the distinction between the three line styles. 
 
## 3. Chart 2 — Gap to the Path to Halving Road Deaths, by Country 
 
### Chart 
 
![Gap to the path to halving road deaths by country](../charts/chart2_gap_by_country.png) 
 
**Title:** Gap to the path to halving road deaths, by country. 
 
### Contrast assessment 
 
| Color pair | Hex codes | Contrast ratio | Result | 
|---|---|---:|---| 
| Red bars against white background | #c0392b / #ffffff | 5.44:1 | Pass | 
| Navy bars against white background | #0b3d6e / #ffffff | 11.01:1 | Pass | 
| Black labels against white background | #000000 / #ffffff | 21:1 | Pass | 
| Black zero reference line against white | #000000 / #ffffff | 21:1 | Pass | 
 
**Tool:** WCAG contrast ratio calculation using the color hex values. WebAIM Contrast Checker can be used for independent verification. 
 
### Color-blind safety 
 
Red bars represent countries behind the benchmark pathway, while navy bars represent countries on or ahead of it. 
 
The chart does not use a red-green color combination. The positive and negative numerical labels and the vertical zero reference line provide additional information beyond color. 
 
An explicit legend is added to make the meaning of the two bar colors clearer. 
 
### Alternative text 
 
A horizontal diverging bar chart comparing the 27 EU countries according to their percentage gap from the 2030 road death reduction pathway. Positive red bars indicate countries behind the pathway, while negative navy bars indicate countries on or ahead of the pathway. Estonia has the largest positive gap, approximately +72%, while Poland has the largest negative gap, approximately -16%. 
 
### Longer description 
 
The countries are arranged according to their percentage gap from the benchmark pathway. Most countries have positive values, indicating that their 2024 road death figures remain above the expected pathway. A smaller group has negative values, indicating that they are on or ahead of the pathway. The zero reference line separates the two groups. 
 
### Changes made or planned 
 
The red and navy bars have sufficient contrast against the white background. 
 
**Planned improvement:** Add a legend explaining the red and navy categories so that the chart remains understandable without relying on color recognition. 
 
## 4. Chart 3 — Road Deaths per Million Inhabitants 
 
### Chart 
 
![Road deaths per million inhabitants](../charts/chart3_road_death_rates.png) 
 
**Title:** Road deaths per million inhabitants (2020 boxed: pandemic). 
 
### Contrast assessment 
 
| Color pair | Hex codes | Contrast ratio | Result | 
|---|---|---:|---| 
| Black text against white background | #000000 / #ffffff | 21:1 | Pass | 
| White numerical labels against some medium-blue cells | Approx. #ffffff / #7ab6d9 | 2.21:1 | Fail | 
| Black numerical labels against light-blue cells | Depends on cell shade | Above 4.5:1 for the assessed light shades | Pass | 
 
**Tool:** WCAG contrast ratio calculation using the Matplotlib Blues color map and WebAIM Contrast Checker for independent verification. 
 
### Color-blind safety 
 
The heatmap uses a sequential single-hue blue color palette rather than a red-green combination. 
 
The numerical values are displayed inside the cells, so readers can access the information without depending only on differences in color intensity. 
 
The year 2020 is also outlined to distinguish the pandemic period. 
 
### Alternative text 
 
A blue heatmap showing road deaths per million inhabitants across the 27 EU countries from 2010 to 2024. Countries are arranged according to their 2024 death rates. Darker blue cells represent higher death rates, while lighter blue cells represent lower rates. Numerical values are displayed inside the cells, and 2020 is outlined to highlight the pandemic year. 
 
### Longer description 
 
The heatmap compares road death rates across EU countries over a 15-year period. It shows considerable differences between countries and changes over time. Romania and Bulgaria have relatively high death rates in 2024, while Sweden and Denmark have relatively low rates. The numerical labels allow individual country-year values to be compared. The outlined 2020 column highlights the pandemic period. 
 
### Changes made or planned 
 
The original heatmap uses white text when the numerical value exceeds 55% of the maximum value. This can produce insufficient contrast on medium-blue backgrounds. 
 
**Planned fix:** Select black or white numerical text dynamically according to the actual background luminance, ensuring a contrast ratio of at least 4.5:1. Increase the numerical label font size from 6 to 8 points to improve readability. 
 
## 5. Chart 4 — Car Ownership and Road Deaths, 2024 
 
### Chart 
 
![Car ownership and road deaths in 2024](../charts/chart4_cars_vs_deaths.png) 
 
**Title:** Car ownership and road deaths, 2024 (Spearman r = -0.15, n = 27). 
 
### Contrast assessment 
 
| Color pair | Hex codes | Contrast ratio | Result | 
|---|---|---:|---| 
| Navy markers against white background | #0b3d6e / #ffffff | 11.01:1 | Pass | 
| Black country labels against white background | #000000 / #ffffff | 21:1 | Pass | 
| Black axis labels against white background | #000000 / #ffffff | 21:1 | Pass | 
 
**Tool:** WCAG contrast ratio calculation using the color hex values. WebAIM Contrast Checker can be used for independent verification. 
 
### Color-blind safety 
 
The scatter plot uses a single navy color for all data points. It does not depend on different colors to distinguish countries. 
 
Country codes are displayed beside the individual points, and the horizontal and vertical positions provide the numerical information. 
 
This approach avoids relying on colour differences to interpret the observations. 
 
### Alternative text 
 
A scatter plot comparing passenger cars per 1,000 inhabitants on the horizontal axis with road deaths per million inhabitants on the vertical axis for the 27 EU countries in 2024. Each navy point represents a country and is labelled with its country code. The title reports a Spearman correlation coefficient of -0.15, indicating a weak negative association. 
 
### Longer description 
 
The scatter plot shows differences in car ownership and road death rates between EU countries. The observations are spread across the chart, with no strong monotonic relationship between the two variables. The Spearman correlation coefficient is -0.15 for 27 countries, indicating a weak negative association. The chart does not demonstrate that car ownership causes changes in road deaths. 
 
### Changes made or planned 
 
The navy markers and black labels have good contrast against the white background. 
 
**Planned improvement:** Increase the figure size and country label font size to improve readability, particularly when the chart is included in the final PDF. 
 
## 6. Color-blindness testing 
 
The four charts were reviewed for dependence on color alone and for the use of red-green combinations. 
 
- Chart 1 uses different line styles and markers. 
- Chart 2 uses signed numerical labels and a zero reference line. 
- Chart 3 uses a sequential blue palette and numerical cell values. 
- Chart 4 uses country labels and a single marker color. 
 
No red-green color pairing is used. 
 
A further simulation using a color-blindness simulator, such as Cobles, should be completed to verify how the charts appear under different types of color-vision deficiency. 
 
## 7. Overall conclusion 
 
The accessibility assessment identified that most of the main chart colours have sufficient contrast against the white background. 
 
However, some improvements are needed, particularly the 2020 highlight in Chart 1 and the numerical text in Chart 3. 
 
The changes also include adding a legend to Chart 2 and improving the label readability of Chart 4. 
 
The accessibility checks and improvements will help make the visualizations clearer and more inclusive. The updated charts will be updated in the final project file. 
 
## 8. Evidence and files 
 
| Item | Repository location | 
|---|---| 
| Python notebook | `EU_RoadDeaths_Data_Visualization.ipynb` | 
| Chart 1 | `charts/chart1_eu_path.png` | 
| Chart 2 | `charts/chart2_gap_by_country.png` | 
| Chart 3 | `charts/chart3_road_death_rates.png` | 
| Chart 4 | `charts/chart4_cars_vs_deaths.png` | 
| Accessibility check | `visualization/accessibility_charts` | 
 
 
