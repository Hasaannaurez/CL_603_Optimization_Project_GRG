# CL 603 - Optimization Course Project

**Author:** Mohammad Hasaan Naurez (23B0388)  
**Topic:** Generalized Reduced Gradient (GRG) Method Implementation

## Project Overview

This repository contains the implementation of the Generalized Reduced Gradient (GRG) method for solving constrained non-linear optimization problems. The project demonstrates the application of the GRG method on two distinct mathematical optimization examples using Python, `numpy`, and `matplotlib` for 3D and 2D visualizations.

## Contents

- **`cl603_GRG_project_code.ipynb`**: The primary Jupyter Notebook containing the Python implementation of the GRG algorithm, problem definitions, and visualization code.

## Implementation Details

The project tackles the following examples:

### Example 1
**Objective Function:** 
Minimize $f(x_1, x_2, x_3) = 4x_1^2 + x_2^2 + 3x_3^2$

**Subject to (Equality Constraint):** 
$2x_1 + 4x_2 - x_3 = 10.0$

- The algorithm isolates independent and dependent variables.
- Calculates the reduced gradient.
- Takes steps in the direction of the negative reduced gradient.
- Uses exact linear restoration to ensure the iterates remain strictly on the constraint plane.
- Generates a 3D plot (`example1_plot.png`) illustrating the GRG path towards the optimal solution on the constraint surface.

### Example 2
**Objective Function:** 
Minimize $f(x_1, x_2) = \frac{6x_1}{x_2} + \frac{x_2}{x_1^2}$

**Subject to:** 
- Equality Constraint: $x_1x_2 = 2.0$
- Inequality Constraint: $x_1 + x_2 \ge 1.0$

This example is solved using two different approaches for the restoration phase:

**Method 1 (Tangent Prediction and Newton-Raphson Restoration):**
- Computes a tangent step prediction for the dependent variable ($x_2$) when moving along the independent variable ($x_1$).
- Uses the Newton-Raphson method to project the guess back onto the non-linear equality constraint ($x_1x_2 = 2$).
- Provides visualizations of the overall optimization path and a detailed view of a single step (Tangent Prediction -> Newton Restoration).

**Method 2 (Direct Restoration):**
- Simplifies the problem by using an exact algebraic substitution for restoration ($x_2 = \frac{2}{x_1}$) since the constraint is invertible.
- Validates that the inequality constraint remains inactive.
- Tracks the gradient, step sizes, and objective function values across iterations.

## Dependencies

To run the notebook locally, ensure you have the following installed:
- `numpy`
- `matplotlib`
- `jupyter` (to open the `.ipynb` file)

## Usage

1. Clone the repository.
2. Open `cl603_GRG_project_code.ipynb` using Jupyter Notebook or Jupyter Lab.
3. Run all cells to see the step-by-step optimization outputs and generated plots.
