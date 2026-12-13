<h1 align="center">Tibco Statistica - Statistics and Predictive Analytics Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6f42c1?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Tibco Statistica - statistical analysis software, predictive modeling, process control, interactive dashboards</i></p>

<p align="center"><img src="./assets/cover.png" alt="Tibco Statistica on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Windows Install Guide</h2>

<p align="center">
  <a href="https://coolworks2008.github.io/tibco-statistica/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Tibco Statistica

Tibco Statistica is a statistics and data analytics suite from Tibco Software for predictive modeling, process control, and interactive dashboards. It ships as a Windows desktop application used by analysts and quality engineers working with structured data.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or higher |
| RAM | 8 GB | 16 GB or more |
| GPU or network | 1280x1024 display | Discrete GPU, license server reachable |
| Storage | 10 GB free space | SSD with 30 GB free space |
| Data import | Local CSV, XLSX, SPSS files | ODBC connection to enterprise database |

## Recipes

### Recipe 1: Import a spreadsheet into a new analysis project

Load tabular data so it becomes an analyzable spreadsheet.

1. Open **File > New** and choose **Spreadsheet** from the document types.
2. Select **File > Open** and pick your XLSX or CSV file.
3. In the import dialog, confirm the header row, delimiter, and variable types.
4. Click **OK** and verify column names and case counts in the data grid.

**Gotcha:** Variables guessed as text cannot be used in numeric analyses until you change the type in the variable specification.

### Recipe 2: Run a descriptive statistics report on selected variables

Produce summary statistics for a numeric block of columns.

1. Select the columns to summarize in the spreadsheet.
2. Open **Statistics > Basic Statistics and Tables**.
3. Choose **Descriptive Statistics** and tick mean, median, and standard deviation.
4. Click **Summary** to write the results into a new workbook.

**Gotcha:** Missing values are handled per the global MD deletion setting, so confirm that setting before reading the output.

### Recipe 3: Fit a multiple regression model
​
Estimate a linear model and inspect coefficients and fit.
​
1. Open **Statistics > Advanced Linear/Nonlinear Models > General Regression Models**.
2. Set the dependent variable and add predictors to the continuous list.
3. On the **Quick** tab, press **OK** to fit the full model.
4. Review the coefficient table and the residual plots in the results workbook.

**Gotcha:** Categorical predictors must be flagged in the variable specification or they are treated as continuous codes.

### Recipe 4: Build a classification tree and score new cases

Grow a decision tree and apply it to unseen rows.

1. Open **Statistics > Data Mining > Generalized Tree-Based Models**.
2. Choose **Classification Trees**, set the target, and select the predictors.
3. Fit with default stopping rules, then prune branches in the tree viewer.
4. Use the **Predictions** tab to write class assignments back to a spreadsheet.

**Gotcha:** New scoring data must contain every predictor variable with matching names and types.
​
### Recipe 5: Create a quality control chart

Monitor a process with a control chart that flags out-of-limit points.

1. Open **Statistics > Industrial Statistics and Six Sigma > Control Charts**.
2. Pick the chart family, such as X-bar and R or individuals charts.
3. Assign the measurement and subgroup columns.
4. Set control limits, then view highlighted violating points on the chart.

**Gotcha:** Subgroup size must stay consistent across the run, or the limit calculations will mislead.

### Recipe 6: Assemble an interactive dashboard from result workbooks

Combine charts from several analyses into one shareable dashboard.

1. Open **File > New > Dashboard**.
2. Drag charts and tables from existing result workbooks onto the canvas.
3. Bind dashboard controls to the workbook variables used as filters.
4. Save the dashboard and export it as a standalone layout for reviewers.

**Gotcha:** Dashboards linked to an analysis lose their data when the source workbook is closed without saving.

## FAQ

### Can Statistica connect directly to a database instead of importing files?
Yes. Use the ODBC query options under the data import menu to query a server and pull results into a spreadsheet, subject to your driver setup.

### What file formats can I exchange with other statistics packages?
Statistica reads and writes SPSS, SAS, and Stata files alongside CSV, XLSX, and its own STA format, using the import and export dialogs.

### Does it support scripting and automation of analyses?
Yes. Statistica includes its own STATISTICA BASIC macro language and COM automation, so repeated analyses can be scripted and run on schedule.

### Can multiple users share a single license installation?
Enterprise deployments use a license server model, where client machines check out seats from a central server rather than each holding a local key.

## Notes
​
Tibco, Statistica, and related marks are trademarks or registered trademarks of Tibco Software Inc. or its subsidiaries. This page is an independent reference for the Windows desktop edition and is not affiliated with or endorsed by Tibco.

<!-- m:b12da64840 -->

