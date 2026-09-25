# Python Fundamentals

Learn Python with notebooks containing explanations, runnable examples, and practice with worked solutions.

## Start here

The new **Typing/** and **Pydantic/** folders each contain three numbered Jupyter notebooks. Start with Typing 1 and follow the order below. You should recognize basic variables, lists, dictionaries, functions, and classes; the lessons explain the new syntax as it appears.

Each notebook is self-contained and includes:

- Markdown explanations before the code, including what every import does and where it comes from.
- Small runnable examples, expected results, and explanations of why they work.
- Common mistakes and safely handled invalid inputs.
- Five practice problems with hints, worked solutions, and checks: **30 exercises in total**.
- A checkpoint and a practical project as the lessons progress.

You do not need to consult external documentation to follow the material taught here. The notebooks progress toward intermediate topics gradually, including the vocabulary and Python features needed for each example.

## Learning order

| Notebook | What you learn | Practice project |
| --- | --- | --- |
| [Typing 1: Foundations](Typing/1_foundations.ipynb) | Variables, functions, collections, unions, None, imports, Optional, Union, Any versus object, static checking | Grade summary |
| [Typing 2: Structured data and callbacks](Typing/2_structured_data_and_callables.ipynb) | Literal, TypedDict, optional keys, dataclasses, Sequence, Mapping, Iterable, Iterator, Callable | Student report |
| [Typing 3: Reusable code](Typing/3_generics_protocols_and_project.ipynb) | TypeVar, Generic, stacks, Protocol, read-only interfaces, TypeGuard, casts | Typed repository |
| [Pydantic 1: Models and validation](Pydantic/1_models_and_validation.ipynb) | BaseModel, errors, missing versus None, Field, defaults, strictness, configuration, JSON | Product importer |
| [Pydantic 2: Nested models and validators](Pydantic/2_nested_models_and_validators.ipynb) | Decimal, Annotated, nested data, field/model validators, dates, aliases, serialization, schema | Booking model |
| [Pydantic 3: Adapters and import project](Pydantic/3_type_adapters_and_project.ipynb) | TypeAdapter, discriminated unions, batch imports, duplicate detection, generic models, JSON files | Resource importer with reports |

These notebooks replace the earlier `.py` lessons and introductory Typing/Pydantic notebooks under Python Basics. The original **Python Basics/** and **Data Science/** lessons remain available.

## Setup

Use **Python 3.10 or newer** and **Pydantic 2**. Open a terminal in the repository folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, create the environment with `py -m venv .venv`, then activate it with `.venv\Scripts\activate` in Command Prompt.

The requirements include Pydantic, JupyterLab and its notebook kernel, and mypy for the optional static-checking experiment. Typing itself is part of Python's standard library. The existing data science notebooks may need additional libraries.

## Open and run in VS Code

1. Open this repository folder in VS Code. If prompted, install the Microsoft Python and Jupyter extensions to run notebooks.
2. Open **Typing/1_foundations.ipynb**.
3. Click **Select Kernel** at the top right, choose **Python Environments**, and select the repository's `.venv` environment.
4. Read each Markdown cell, then run the next code cell with **Shift+Enter**. Later cells use earlier definitions.
5. Use **Restart Kernel**, then **Run All**, whenever you want to verify a notebook from a clean state.

A kernel is the Python process that remembers your variables. If you see `NameError`, run the earlier cells. If an import fails, check that the selected kernel is the environment where requirements were installed.

Alternatively, launch JupyterLab from the activated environment:

```bash
python -m jupyter lab
```

## Practice effectively

Predict each result before running the cell. Add a new code cell above a worked solution to attempt the exercise yourself. Compare the solution afterward, then change inputs and try boundary cases. Every notebook can run top to bottom without completing the exercises first; there are no unfinished code stubs.

Example outputs are saved so you can read them before running. Expected failures are caught and explained. Assertions check results; they are not substitutes for real input validation.

For optional mypy practice, copy a small example into a separate `practice.py` file and run:

```bash
python -m mypy --strict practice.py
```

Do not pass `.ipynb` files directly to mypy: their format is JSON rather than plain Python. Typing 1 includes a complete, deliberately incorrect example and explains how to fix it.
