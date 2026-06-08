# Meteorological Radar Data Processing and Excel Report Generation System

## Overview

This project is a Django-based web application developed to automate the processing of raw meteorological radar data files. The application enables users to provide a directory containing multiple radar files, extracts key weather-related parameters using the Py-ART library, applies data filtering and statistical analysis, and generates a consolidated Excel report for further analysis.

The generated dataset can be used for weather monitoring, forecasting, research, and machine learning applications.

---

## Features

* Read and process multiple radar files from a specified directory.
* Extract important meteorological parameters from each radar file:

  * Time
  * Reflectivity
  * Velocity
  * Total Power
  * Spectrum Width
* Filter invalid and noisy radar measurements.
* Compute representative values using statistical analysis.
* Consolidate data from multiple files into a single Excel (`.xls`) report.
* Simple web-based interface built with Django.

---

## System Workflow

1. User provides the path to a directory containing radar data files.
2. The application reads each radar file using the Py-ART library.
3. Relevant radar parameters are extracted.
4. Data filtering is applied to remove out-of-range values.
5. Statistical methods are used to determine representative values for each parameter.
6. Results from all files are combined into a single Excel report.
7. The generated report is available for further weather analysis and forecasting.

---

## My Contributions

### Data Extraction and Transformation

* Developed the radar data extraction module.
* Parsed raw radar files using Py-ART.
* Extracted meteorological parameters such as:

  * Reflectivity
  * Velocity
  * Total Power
  * Spectrum Width
  * Timestamp
* Implemented filtering logic to eliminate invalid and noisy measurements.
* Applied statistical methods to derive representative values from radar observations.

### Automation and Reporting

* Automated batch processing of radar files from a user-selected directory.
* Consolidated extracted data into a single Excel report.
* Generated structured datasets suitable for downstream analysis and machine learning workflows.

### Web Application Development

* Integrated the processing workflow into a Django web application.
* Developed the backend logic for file handling and report generation.

---

## Technologies Used

| Technology        | Purpose                                   |
| ----------------- | ----------------------------------------- |
| Python            | Core programming language                 |
| Django            | Web application framework                 |
| Py-ART            | Radar data processing and analysis        |
| NumPy             | Numerical computations and filtering      |
| Pandas            | Data manipulation                         |
| XLWT              | Excel file generation                     |
| Statistics Module | Statistical analysis and mode calculation |

---

## Sample Output

| TIME     | NAME         | REFLECTIVITY | VELOCITY | POWER | SPECTRUM_WIDTH |
| -------- | ------------ | ------------ | -------- | ----- | -------------- |
| 00:00:25 | NGP1802141.0 | -1.007874    | 2.5      | 2.5   | 0.36956692     |
| 00:00:25 | NGP1802141.0 | 0.37         | 2.5      | 2.5   | 0.37           |

---

## Use Cases

* Weather monitoring
* Radar data analysis
* Meteorological research
* Data preparation for machine learning models
* Forecasting support systems



## Author

Developed as part of a meteorological radar data processing and weather analytics project, with primary responsibility for radar data extraction, transformation, automation, and report generation.
