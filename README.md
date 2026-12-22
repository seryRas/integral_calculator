# Integral Calculator

A Python desktop GUI application for computing single and double symbolic/definite integrals and plotting 2D curves and 3D surfaces. Built with Tkinter, CustomTkinter, SymPy, NumPy, and Matplotlib.

## Features & How It Works

- **Expression parsing:** Input expressions (with `^` converted to `**`) are parsed into SymPy expressions using `sympy.sympify` and compiled to NumPy callables with `sympy.lambdify(..., "numpy")`.
- **Single integral (`f(x)`):**
  - Computes the symbolic antiderivative (`sympy.integrate(expr, x)`), displayed using Unicode pretty-printing (`sympy.pretty`).
  - Evaluates the definite integral over `[X Od, X Do]` (rounded to 3 decimal places, or displayed as `∞` / `-∞`).
  - Plots `f(x)` over 1,000 evenly spaced points (`numpy.linspace`) in an embedded Matplotlib canvas.
- **Double integral (`f(x, y)`):**
  - Computes the iterated symbolic integral (`sympy.integrate(expr, y, x)`) and definite integral over rectangular bounds `y ∈ [Y Od, Y Do]`, `x ∈ [X Od, X Do]`.
  - Plots `f(x, y)` as a 3D surface (`plot_surface`, `viridis` colormap with colorbar) over a 500×500 `numpy.meshgrid`.
- **Default bounds:** Leaving a bound empty (or entering a non-numeric value) defaults to `[-∞, ∞]` for integration and `[-100, 100]` for plotting.
- **UI language:** Window controls and labels are in Slovak.

## Prerequisites & Running

- Python 3.x with Tkinter support (on Debian/Ubuntu: `sudo apt install python3-tk`).

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

## Usage Examples

### Single Integral (`Integrál`)
- **Function:** `x^2 + sin(x)`
- **Bounds (`X Od` / `X Do`):** `0` and `3.14`
- Click **Vypočítaj Integrál** to display the antiderivative and definite value, or **Vykresli Graf Funkcie** to render the 2D plot.
- Leaving bounds empty evaluates over `(-∞, ∞)` (e.g., `exp(-x^2)` → `1.772`) and plots over `[-100, 100]`.

### Double Integral (`Dvojný Integrál`)
- **Function:** `sin(x) * cos(y)` (or `x^2 + y^2`)
- **Bounds (`X Od` / `X Do`, `Y Od` / `Y Do`):** `-3` to `3` and `-3` to `3`
- Click **Vypočítaj Integrál** to compute the double integral, or **Vykresli Graf Funkcie** to render the 3D surface.

## Testing

There is currently no automated test suite; verification is performed by running the GUI application and testing expressions directly.

## Limitations & Design Notes

- Supports rectangular integration domains with numeric bounds (or `±∞` when omitted).
- Input errors and unevaluated/complex results in single integration are not caught with GUI error dialogs (exceptions are raised to the console).
- Constant functions (e.g., `5`) evaluate to a scalar in `lambdify` rather than an array matching `x` / `X`, so plotting constant expressions fails.
- `main.py` defines an unused `text_to_function_3d` helper; triple integration is not wired into the GUI.
- Symbolic integration and plotting run synchronously on the Tkinter event loop, so heavy expressions can temporarily freeze the UI.
