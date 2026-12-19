# Computational Theory Assessment

This repository contains my assessment for the Computational Theory module.
Everything is in a single Python [Jupyter](https://jupyter.org/) notebook, [`problems.ipynb`](problems.ipynb), which builds the SHA-256 hash function step by step from the [FIPS 180-4 Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf).

## Quick look
You can view or run the notebook in your browser:

- [View on GitHub](problems.ipynb): GitHub shows the notebook with its saved outputs
- [View on nbviewer](https://nbviewer.org/urls/raw.githubusercontent.com/obnwachukwu/computational-theory/main/problems.ipynb): a cleaner read-only view
- [Open in Google Colab](https://colab.research.google.com/github/obnwachukwu/computational-theory/blob/main/problems.ipynb): run the notebook in the browser

## About the notebook
Problems 1 to 6 build up the SHA-256 implementation.
They start with how SHA-256 represents its data, then build the bitwise functions, the round constants, message padding and the compression function.
Problem 6 puts these together into a complete `sha256` function and checks its output against Python's built-in `hashlib`.
Each of these problems includes my understanding of the task, research with references, code and tests.

## Contents
- `problems.ipynb`: the notebook with all problems, explanations, code and tests
- `requirements.txt`: the approved Python packages

## Setup
Tested with [Python](https://www.python.org/downloads/) 3.14.3. You also need [Git](https://git-scm.com/).
If you do not have Python installed, [Anaconda](https://www.anaconda.com/download) or [uv](https://docs.astral.sh/uv/) are easy ways to get it.

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/obnwachukwu/computational-theory.git
cd computational-theory
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

Or on macOS/Linux:

```bash
source .venv/bin/activate
```

Then install the packages:

```bash
pip install -r requirements.txt
```

See the Python documentation for [`venv`](https://docs.python.org/3/library/venv.html) and the [pip user guide](https://pip.pypa.io/en/stable/user_guide/) for more on these steps.

## Usage
Open `problems.ipynb` in [VS Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks) or [JupyterLab](https://jupyterlab.readthedocs.io/), select the `.venv` kernel, and click Run All.

Or open it from the terminal, with the environment activated:

```bash
jupyter lab problems.ipynb
```

## Tools and references
- [NumPy](https://numpy.org/doc/stable/): used for fixed-width 32-bit unsigned integers (`numpy.uint32`)
- [FIPS 180-4 Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf): the specification for SHA-256 that the problems are based on
- [GitHub Issues](https://docs.github.com/en/issues): used to track progress on each problem

## Use of AI
I used Claude and ChatGPT as learning and programming aids. I used them to:
- help write and check tests
- write comments in the code
- structure the notebook (headings and sections)
- check grammar in the explanations
- explain parts of the code so I could understand them before making changes
