# Python Fundamentals

Jupyter notebooks covering Python basics and introductory data science.

## Learning path

- **Python Basics/**: fundamentals, collections, searching, functions, modules, and classes (lessons 1–12).
- [13. Typing basics](Python%20Basics/13.%20Typing%20basics.ipynb): annotations, typed collections, unions, nullable values, Literal, TypedDict, and Any.
- [14. Pydantic basics](Python%20Basics/14.%20Pydantic%20basics.ipynb): models, defaults, validation errors, strict mode, nested data, serialization, and validators.
- **Data Science/**: NumPy, pandas, Matplotlib, Seaborn, and OpenCV notebooks.

## Run the new lessons

Use Python 3.10 or newer. From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

On Windows, create the environment with `py -m venv .venv` and activate it with `.venv\Scripts\activate` in Command Prompt.

Open lesson 13, then lesson 14, and run each notebook from top to bottom. Select the kernel belonging to this virtual environment. Expected validation failures are caught so **Run All** completes. Each lesson ends with practice exercises.

`requirements.txt` covers the new lessons and notebook interface. Existing data science notebooks require their own libraries. Typing is part of Python's standard library; Pydantic examples use its version 2 API.
