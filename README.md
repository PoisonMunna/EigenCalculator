# Eigenvalue Calculator

A single-file, client-side web application that computes the **eigenvalues** and **eigenvectors** of real square matrices up to 6×6. All calculations run entirely in the browser—no server, no API calls, no dependencies to install.

![Dark-themed eigenvalue calculator UI](https://img.shields.io/badge/UI-Dark_Mode-1a1a2e?style=flat-square) ![No dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen?style=flat-square) ![Single file](https://img.shields.io/badge/delivery-single__HTML-blue?style=flat-square)

---

## Features

- **Flexible Matrix Sizes** — Supports 2×2 through 6×6 matrices.
- **Real & Complex Eigenvalues** — Handles both real eigenvalues and complex conjugate pairs.
- **Eigenvector Computation** — Calculates corresponding eigenvectors, including real and imaginary components for complex eigenvalues.
- **Built-in Verification** — Every eigenpair is verified by computing ‖Av − λv‖, with the error displayed on each result card.
- **Summary Statistics** — Displays trace, determinant, and counts of real vs. complex eigenvalues.
- **Preset Examples** — Cycle through 6 curated matrices (symmetric, tridiagonal, rotation, circulant, block diagonal, etc.).
- **Random Generator** — Instantly fill the matrix with random values for experimentation.
- **Keyboard Friendly** — Tab navigation between cells, `Enter` to move to the next cell, `Ctrl+Enter` to calculate.
- **Responsive Design** — Works on desktop and mobile screens.
- **Zero Dependencies** — Everything is self-contained in a single `.html` file.

---

## How to Use

1. **Open the file** — Save the HTML file and open it in any modern web browser (Chrome, Firefox, Safari, Edge).
2. **Select matrix size** — Click the dimension buttons (2×2, 3×3, ..., 6×6) at the top.
3. **Enter your matrix** — Click on each cell and type a number. You can also:
   - Click **Random** to generate a random matrix.
   - Click **Example** to load a pre-built matrix.
   - Click **Clear** to reset all cells.
4. **Calculate** — Press the **Calculate** button (or `Ctrl+Enter`).
5. **View results** — Scroll down to see:
   - A summary panel (real/complex counts, trace, determinant).
   - Individual cards for each eigenvalue and its corresponding eigenvector.
   - A verification badge showing the numerical error.

---

## Algorithms Used

All linear algebra is implemented from scratch in vanilla JavaScript using 64-bit floating-point arithmetic.

### 1. Hessenberg Reduction
The input matrix is first reduced to **upper Hessenberg form** using Householder reflections. This step preserves eigenvalues while making the subsequent QR iteration converge significantly faster.

### 2. QR Algorithm with Wilkinson Shifts
The core eigenvalue computation uses the **implicit QR algorithm**:
- **Wilkinson shift** — Uses the eigenvalue of the bottom-right 2×2 block closest to the bottom-right element as a shift to accelerate convergence.
- **Deflation** — When a subdiagonal element becomes negligible (< 10⁻¹²), the matrix is split (deflated) into smaller blocks.
- **2×2 block detection** — Conjugate complex eigenvalue pairs are extracted directly from unreduced 2×2 diagonal blocks using the quadratic formula.

### 3. Eigenvector Computation
- **Real eigenvalues** — The null space of (A − λI) is found via **Gaussian elimination with partial pivoting**. The free variable is set to 1, and the remaining components are solved by back-substitution.
- **Complex eigenvalues** — A **2n × 2n real augmented system** is constructed from (A − (α + βi)I), and Gaussian elimination recovers both the real and imaginary parts of the eigenvector.

### 4. Verification
Each eigenpair (λ, v) is verified by computing:

$$\text{error} = \| Av - \lambda v \|_\infty$$

A badge displays whether the error is within acceptable tolerance (< 10⁻⁶).

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Structure | HTML5 |
| Styling | CSS3 + Tailwind CSS (CDN) |
| Logic | Vanilla JavaScript (ES6) |
| Fonts | Google Fonts (Space Grotesk, JetBrains Mono) |
| Icons | Font Awesome 6 (CDN) |

---

## Limitations

- **Maximum size is 6×6** — The UI and iteration limits are tuned for matrices of this scale. Larger matrices would require more robust algorithms (e.g., implicit double-shift QR).
- **Numerical precision** — Uses standard 64-bit floats. Matrices with very large condition numbers or near-degenerate eigenvalues may show reduced precision.
- **Defective matrices** — Matrices that are not diagonalizable (e.g., Jordan blocks) may not yield linearly independent eigenvectors. The null space finder will still return a vector, but it may not form a complete basis.
- **Real inputs only** — The input matrix must have real entries. Complex input matrices are not supported.

---

## Project Structure

Since everything is in a single file, there's no build step or folder structure:

```bash  
eigenvalue-calculator/    
└── index.html    
```
---