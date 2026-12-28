# NumPy Practice Set

A collection of Jupyter notebooks for practicing NumPy fundamentals through
short examples.

## Topics

1. **Arrays** — array dimensions and constructors such as `zeros`, `ones`,
   `arange`, `eye`, and `linspace`
2. **Random numbers** — `rand`, `randn`, `ranf`, and `randint`
3. **Data types** — inspecting NumPy array data types
4. **Arithmetic operations** — element-wise arithmetic on one- and two-dimensional arrays
5. **Arithmetic functions** — minimum/maximum, square roots, trigonometric functions,
   cumulative sums, and axis operations
6. **Shape and reshaping** — inspecting dimensions and reshaping arrays
7. **Broadcasting** — combining arrays with compatible shapes

## Setup

Use Python 3.12 or later. Create and activate a virtual environment, then install
the dependencies:

```bash
python -m venv .venv
```

On Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the requirements and start Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open a notebook and run its cells from top to bottom.
