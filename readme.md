# Data Science – Statistics Correlation

## Introduction
This project demonstrates the concept of **correlation in statistics**, an essential topic in data science. Correlation helps us understand the strength and direction of the relationship between two numerical variables. Using Python and common data science libraries, we explore different types of correlations through practical examples and visualizations.

The **correlation coefficient** always ranges between **-1 and 1**:
- **1** indicates a perfect positive linear relationship  
- **0** indicates no linear relationship  
- **-1** indicates a perfect negative linear relationship  

These concepts are illustrated using real and simulated datasets.

## Project Overview
The project uses a dataset (`Sports.xlsx`) containing fitness-related data such as average pulse, calorie burnage, duration, and maximum pulse. By plotting these variables against each other, we visually analyze how correlation behaves in different scenarios.

Three main cases are covered:
1. **Perfect positive correlation** between *Average Pulse* and *Calorie Burnage*
2. **Perfect negative correlation** between *Hours Worked Before Training* and *Calorie Burnage*
3. **No linear correlation** between *Duration* and *Max Pulse*

These examples help clarify how correlation coefficients reflect real-world relationships.

## Code Explanation
The project is implemented using **Python** with the following libraries:
- `pandas` for data handling
- `numpy` for numerical operations
- `matplotlib` for data visualization

Scatter plots and line plots are used to visually represent correlations. Additionally, a **correlation matrix** is generated using the `corr()` function to show the correlation coefficients between all numerical variables in the dataset. The output is rounded to two decimal places for clarity.

## Conclusion
This project provides a practical and visual understanding of statistical correlation in data science. By combining theory, code, and plots, it clearly demonstrates how different types of relationships appear in real data. Understanding correlation is a fundamental step toward more advanced topics such as regression, feature selection, and predictive modeling.
