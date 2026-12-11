# Python-Libraries

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
  <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge" alt="Active">
</p>

<p align="center">
  <strong>A structured collection of Python library notes, practical code examples, and hands-on Jupyter Notebooks for learning Data Science, Data Analytics, Data Visualization, Statistics, and Machine Learning.</strong>
</p>

<p align="center">
  <a href="#-about-the-project">About</a> •
  <a href="#-repository-structure">Structure</a> •
  <a href="#-libraries-covered">Libraries</a> •
  <a href="#-getting-started">Installation</a> •
  <a href="#-learning-roadmap">Roadmap</a> •
  <a href="#-contributing">Contributing</a>
</p>

---

## About the Project

**Python-Libraries** is an educational repository created to explore and understand some of the most widely used Python libraries across the fields of Data Science, Data Analytics, Scientific Computing, Statistics, and Machine Learning.

The repository brings together structured Jupyter Notebooks, fundamental concepts, practical implementations, and coding examples in one organised learning resource.

Rather than focusing only on theoretical explanations, the goal is to understand how these libraries work, explore their functionalities, and learn how they can be applied to practical problems.

Whether you are beginning your Python journey or strengthening your technical foundations, this repository aims to provide a useful reference for continuous learning and practice.

## Objectives

- Build a strong understanding of commonly used Python libraries.
- Explore important functions, methods, and programming concepts.
- Learn numerical computing and scientific calculations.
- Understand data manipulation and preprocessing.
- Develop data visualization skills.
- Explore statistical concepts and analytical techniques.
- Understand machine learning and deep learning fundamentals.
- Practise Python through structured examples and exercises.
- Create an organised reference for future projects and applications.

## Repository Structure

The repository is organised into five major categories, each focusing on a specific area of Python development and data-related computing.

```text
Python-Libraries/
│
├── 01_Numerical_Computing/
│   ├── Numpy.ipynb
│   └── Scipy.ipynb
│
├── 02_Data_Manipulation/
│   ├── OpenPyXL.ipynb
│   └── Pandas.ipynb
│
├── 03_Data_Visualization/
│   ├── Matplotlib.ipynb
│   └── Seaborn.ipynb
│
├── 04_Statistics/
│   ├── Statistics.ipynb
│   └── Statsmodel.ipynb
│
├── 05_Machine_Learning/
│   ├── PyTorch.ipynb
│   ├── Scikit_Learn.ipynb
│   └── TensorFlow.ipynb
│
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
├── requirements.txt
└── README.md
```

## Libraries Covered

### 01. Numerical Computing

Exploring numerical operations, mathematical computations, scientific functions, and multidimensional arrays.

| Library | Description | Documentation |
|---|---|---|
| NumPy | Numerical computing, arrays, and mathematical operations | [Official Docs](https://numpy.org/doc/) |
| SciPy | Scientific computing, optimisation, and advanced mathematical functions | [Official Docs](https://docs.scipy.org/doc/scipy/) |

### 02. Data Manipulation

Learning how to work with structured datasets, perform data cleaning, transform information, and handle spreadsheets.

| Library | Description | Documentation |
|---|---|---|
| Pandas | DataFrames, data cleaning, filtering, grouping, and analysis | [Official Docs](https://pandas.pydata.org/docs/) |
| OpenPyXL | Reading, writing, and modifying Excel workbooks | [Official Docs](https://openpyxl.readthedocs.io/) |

### 03. Data Visualization

Understanding how to represent information visually, create meaningful charts, and communicate insights through graphical representations.

| Library | Description | Documentation |
|---|---|---|
| Matplotlib | Creating charts, graphs, and static visualizations | [Official Docs](https://matplotlib.org/stable/) |
| Seaborn | Statistical data visualization and advanced plotting | [Official Docs](https://seaborn.pydata.org/) |

### 04. Statistics

Exploring statistical concepts, mathematical calculations, statistical analysis, and modelling techniques.

| Library | Description | Documentation |
|---|---|---|
| Statistics | Built-in Python functions for statistical calculations | [Official Docs](https://docs.python.org/3/library/statistics.html) |
| Statsmodels | Statistical modelling, regression, and hypothesis testing | [Official Docs](https://www.statsmodels.org/) |

### 05. Machine Learning

Exploring machine learning algorithms, predictive modelling, neural networks, and deep learning frameworks.

| Library | Description | Documentation |
|---|---|---|
| Scikit-Learn | Machine learning algorithms, preprocessing, and model evaluation | [Official Docs](https://scikit-learn.org/stable/) |
| TensorFlow | Machine learning and deep learning framework | [Official Docs](https://www.tensorflow.org/) |
| PyTorch | Deep learning, tensors, and neural network development | [Official Docs](https://pytorch.org/docs/stable/index.html) |

---

## Learning Roadmap

The repository follows a progression from foundational numerical computing to machine learning.

| Stage | Learning Area | Recommended Focus |
|---|---|---|
| 01 | Numerical Computing | NumPy, SciPy |
| 02 | Data Manipulation | Pandas, OpenPyXL |
| 03 | Data Visualization | Matplotlib, Seaborn |
| 04 | Statistics | Statistics, Statsmodels |
| 05 | Machine Learning | Scikit-Learn, TensorFlow, PyTorch |

**Suggested learning approach:**

1. Understand the fundamentals of each library.
2. Explore important functions and methods.
3. Practise with the provided code examples.
4. Experiment with different inputs and datasets.
5. Apply the concepts to practical problems.
6. Revisit previous notebooks to strengthen understanding.

## Getting Started

You can explore this repository directly on GitHub or download it to your local machine to run the Jupyter Notebooks.

### Prerequisites

Before getting started, make sure you have:

- Python 3.x
- pip (Python package installer)
- Jupyter Notebook or JupyterLab
- Basic familiarity with Python programming

### 1. Clone the Repository

```bash
git clone https://github.com/prriyayadav/Python-Libraries.git
```

### 2. Navigate to the Project Directory

```bash
cd Python-Libraries
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook you want to explore and start learning!

**Note:** TensorFlow and PyTorch installations can vary depending on your operating system, hardware, and Python version. Refer to their official installation documentation if you encounter compatibility issues.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| Jupyter Notebook | Interactive learning and code execution |
| NumPy | Numerical computing |
| SciPy | Scientific computing |
| Pandas | Data manipulation |
| OpenPyXL | Excel file operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Statistics | Statistical calculations |
| Statsmodels | Statistical analysis and modelling |
| Scikit-Learn | Machine learning |
| TensorFlow | Deep learning |
| PyTorch | Deep learning |

## Who Is This Repository For?

This repository may be useful for:

- Beginners learning Python libraries.
- Students studying Computer Science and related fields.
- Aspiring Data Analysts and Data Scientists.
- Learners exploring Machine Learning and Artificial Intelligence.
- Developers looking for Python code references.
- Anyone interested in strengthening their practical Python skills.

## Contributing

Contributions are welcome!

If you would like to improve an existing notebook, correct an error, add useful examples, or suggest improvements, you are welcome to contribute.

Please read the [CONTRIBUTING.md](CONTRIBUTING.md) file before submitting a contribution.

You can contribute by:

- Improving existing code examples.
- Adding explanations and practical exercises.
- Fixing bugs or incorrect implementations.
- Improving documentation.
- Suggesting improvements to the repository.

Please follow the existing folder structure and keep contributions clear, organised, and beginner-friendly.

## Issues and Suggestions

Found an error or have an idea for improvement?

Feel free to open an [Issue](../../issues) and share your suggestions.

Constructive feedback and community contributions are appreciated.

## License

This project is distributed under the **MIT License**.

You are free to use, modify, and distribute the code in accordance with the terms of the licence.

See the [LICENSE](LICENSE) file for more information.

## Acknowledgements

- The Python community for its extensive ecosystem of libraries.
- The developers and maintainers of the open-source libraries covered in this repository.
- The official documentation and learning resources that support continuous learning.
- Everyone who contributes to making open-source education more accessible.

---

<p align="center">
  <strong>Learn. Practise. Explore. Build.</strong>
</p>

## Author

**Priya Yadav**

Computer Science student passionate about Python, Data Science, Data Analytics, and Machine Learning.

- GitHub Profile: [@prriyayadav](https://github.com/prriyayadav)
- Project Repository: [Python-Libraries](https://github.com/prriyayadav/Python-Libraries)

If you find this repository useful, consider giving it a star!


<p align="center">
  Made with Python and a passion for continuous learning.
</p>
