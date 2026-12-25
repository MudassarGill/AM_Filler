# AM_filler
<div align="center">

[![PyPI](https://img.shields.io/pypi/v/am-filler?style=for-the-badge&logo=pypi&logoColor=white)](https://pypi.org/project/am-filler/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Stars](https://img.shields.io/github/stars/MudassarGill/AM_Filler?style=for-the-badge&logo=github)](https://github.com/MudassarGill/AM_Filler)

</div>

> **Automatic Missing Value Filler** - Fill missing values in datasets intelligently with one line of code.

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🚀 Overview

AM_filler is a Python library that **automatically detects column types** and fills missing values using the **best strategy** — without any user configuration. It saves time and prepares datasets for ML/DL tasks in one line of code.

![Distribution Logic](docs/images/distribution_logic.png)

### Why AM_filler?

| Feature | sklearn/PyCaret | AM_filler |
|---------|-----------------|-----------|
| Choose imputation strategy | Manual | **Automatic** |
| Handle text columns | Limited | **Built-in** |
| Configuration required | Yes | **None** |
| One-line usage | No | **Yes** |

---

## Installation

### Install from PyPI

```bash
pip install am-filler
```

### Install from Source

```bash
git clone https://github.com/MudassarGill/AM_Filler.git
cd AM_Filler
pip install -e .
```

### Quick Start

```python
import pandas as pd
from am_filler import AMFiller

df = pd.read_csv("data.csv")

df_clean = AMFiller().fit_transform(df)

print(df_clean.head())
```

[View AM_Filler on PyPI](https://pypi.org/project/am-filler/)



## 🧠 How It Works - The Logic

AM_Filler uses intelligent algorithms to determine how to fill missing data:

### 1. Numeric Data (Intelligence)
It checks the **distribution** of data before deciding:
*   **Normal Distribution**: Uses **MEAN**.
*   **Skewed / Outliers**: Uses **MEDIAN**.

*(See the graph above for visual representation)*

### 2. Context-Aware Text Filling
Unlike other libraries that drop text or fill with "Missing", AM_Filler uses context-aware templates:
*   **Description**: "Information not available."
*   **Feedback**: "No review provided."
*   etc.

### 3. Categorical Data
*   Uses **MODE** (Most frequent value).

---

## 📁 Project Structure

```
AM_filler/
├── am_filler/
│   ├── __init__.py      # Public API exports
│   ├── core.py          # Main AMFiller class
│   ├── numeric.py       # Numeric imputation (smart mean/median)
│   ├── categorical.py   # Categorical imputation (mode)
│   ├── text.py          # Text imputation (sentences)
│   └── utils.py         # Helper functions
├── examples/
│   └── test_notebook.ipynb # Interactive Demo!
├── docs/
│   └── images/          # Documentation assets
├── README.md
├── pyproject.toml
└── setup.py
```

---

## 🧪 Running Tests

```bash
# Install test dependencies
pip install pytest

# Run all tests
pytest tests/ -v
```

---
## Author

### Mudassar Hussain

AI Engineer | Full-Stack Developer | Python Package Developer

- [GitHub](https://github.com/MudassarGill)
- [LinkedIn](https://www.linkedin.com/in/mudassar-hussain-ai/)
- [Portfolio](https://mudassar-hussain-portfolio.netlify.app/)
- [Hire Me on Upwork](https://www.upwork.com/freelancers/~017634240740cb64f7)

## Other Python Libraries

- [PreMLCheck](https://pypi.org/project/premlcheck/) — Machine learning dataset validation and quality analysis.
- [AutoPX](https://pypi.org/project/AutoPX/) — Automated NLP text preprocessing with explainability.

If you find AM_Filler useful, consider starring the repository.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
