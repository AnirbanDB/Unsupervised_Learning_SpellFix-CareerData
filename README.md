# KDAG Task 1 - Fuzzy String Matching for Career Aspirations

This project implements a fuzzy string matching algorithm to correct misspelled career aspirations from student survey data and visualize the results.

## Overview

The notebook uses the **Damerau-Levenshtein distance** algorithm to match misspelled career options to their correct forms, then generates a bar chart showing the distribution of career aspirations among students.

## Features

- Fuzzy string matching using Damerau-Levenshtein distance
- Automatic spelling correction for career options
- Data visualization with bar charts

## Supported Career Options

The system recognizes and corrects entries to these career options:
- Doctor
- Lawyer
- Teacher
- Engineer
- Accountant
- Nurse
- Police
- Architect
- Dentist
- Pharmacist

## Files

- `fuzzy.ipynb` - Main Jupyter notebook with the implementation
- `TaskData.xlsx` - Input data containing student responses
- `TASK 1.pdf` - Task description document

## Requirements

- Python 3.x
- pandas
- matplotlib
- openpyxl (for reading Excel files)

## Installation

```bash
pip install pandas matplotlib openpyxl
```

## Usage

1. Ensure `TaskData.xlsx` is in the same directory as the notebook
2. Open `fuzzy.ipynb` in Jupyter Notebook or JupyterLab
3. Run all cells to process the data and generate the visualization

## Algorithm

The Damerau-Levenshtein distance measures the minimum number of operations (insertions, deletions, substitutions, and transpositions) needed to transform one string into another. This makes it effective for correcting common typing errors.
