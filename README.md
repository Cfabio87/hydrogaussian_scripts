# HydroGaussian Scripts Documentation

Overview:
The HydroGaussian Scripts provide a set of Python scripts to analyze daily water level (WL) data from multiple stations using Gaussian Mixture Models (GMM) and multi-Gaussian fitting. These scripts allow reproducible generation of figures illustrating the statistical behavior and temporal evolution of water levels.

Key features:
- Fit Gaussian Mixture Models (GMM) to daily WL data.
- Perform multi-Gaussian curve fitting for individual years or periods.
- Generate probability density histograms, component plots, and scatter plots.
- Calculate goodness-of-fit metrics (R², MSE, MAE) for all fitted curves.

Scripts and Descriptions:

1. gmm.py
   - Purpose: Fit Gaussian Mixture Models to combined daily water level data and plot histograms with Gaussian components.
   - Inputs:
     - WL_santa_maria_do_boiacu.csv
     - WL_serrinha.csv
     - WL_moura.csv
   - Outputs:
     - GMM_Fits.pdf with two subplots:
       1. Santa Maria do Boiaçú + Serrinha
       2. Moura
   - Features:
     - Automatically selects the best number of GMM components using Bayesian Information Criterion (BIC).
     - Displays individual Gaussian components along with the combined fit.
     - Handles missing data by removing NaNs before fitting.

2. hydrogaussian_1.py
   - Purpose: Fit multiple Gaussian curves to daily WL data for selected years (2020–2022), sum stations Santa Maria do Boiaçú + Serrinha, and generate scatter plots with statistical metrics.
   - Inputs: Same CSV files as above.
   - Outputs: gaussians.pdf with:
     - Left column: Observed WL curves with fitted Gaussians and individual components.
     - Right column: Scatter plots comparing observed vs. fitted curves with linear regression, R², MSE, and MAE values.
   - Features:
     - Multi-Gaussian fitting per year with error handling for failed fits.
     - Annotated equations for individual Gaussian components.
     - Dynamic adjustment of Gaussian positions for better visualization.

3. hydrogaussian_2.py
   - Purpose: Fit multi-Gaussian curves to Moura station data (2000–2023) and generate a heatmap illustrating temporal evolution.
   - Inputs: WL_moura.csv
   - Outputs:
     - CSV: gaussian_fits_moura.csv containing fitted curves.
     - PNG: heatmap_gaussian_moura.png with days of the year on x-axis and years on y-axis.
   - Features:
     - Multi-Gaussian fitting per year.
     - Visualization of temporal evolution using heatmaps.
     - Provides informative color scales with labeled axes.

Requirements:
- Python 3.10+
- Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn, scipy
- Optional: LaTeX installed for rendering plot labels

Usage Instructions:
1. Install required Python libraries:
   pip install pandas numpy matplotlib seaborn scikit-learn scipy
2. Place the CSV input files in the repository folder.
3. Run scripts as needed:
   python gmm.py
   python hydrogaussian_1.py
   python hydrogaussian_2.py
5. Output files (PDF, PNG, CSV) will be saved in the same folder.

Notes and Recommendations:
- Input CSVs must have columns with year/month labels (YYYY/YY) and daily water level values in centimeters.
- Scripts convert WL values to meters internally for consistency.
- Scripts are robust to missing values but may warn if GMM or Gaussian fitting fails for a particular year.
- This documentation is designed for reproducibility and can be used as a reference for similar hydrological data analysis.

