# Hi, I'm Brodric Winston

**Chemical & Biomolecular Engineering @ Georgia Tech** | Minor in Mathematics | Undergraduate TA (CS 1371)

I'm a sophomore interested in the intersection of **energy markets, quantitative modeling, and process engineering**. I build data-driven tools in Python, SQL, and MATLAB to analyze commodity spreads, optimize physical systems, and automate engineering calculations.

---

### Featured Projects

* **[Refinery Crack Spread & Yield Optimization Model](https://github.com/Brody-Winz/refinery-crack-spread)**  
  An end-to-end quantitative modeling and backtesting pipeline in **Python (pandas, SciPy)** and **SQLite** analyzing 3-2-1 crack spreads (`CL=F`, `RB=F`, `HO=F`) and optimizing daily refinery crude/mode selection via linear programming.
  * Implemented Z-score mean-reversion backtesting with strict look-ahead bias prevention (`.shift(1)`).
  * Upgraded risk controls with volatility sizing, hysteresis, a seasonal Feb–Apr short filter, and ±3σ stop-losses—improving annualized Sharpe from `0.15` to `0.59` (`$73.02/bbl` cumulative net P&L across 119 trades) and reducing max drawdown from `-51.20%` to `-25.40%`.

* **[Shell-and-Tube Heat Exchanger Cost Optimizer](https://github.com/Brody-Winz/shell-tube-hx-optimizer)**  
  A nonlinear engineering optimization model in **MATLAB (`fmincon`, SQP)** that minimizes total annualized capital and pumping cost for a counter-current **420 kW** water-to-water heat exchanger across four coupled design variables (`L`, `D_s`, `N_t`, `D_o`).
  * Coupled tube-side Dittus-Boelter, shell-side Kern, and Darcy-Weisbach/Blasius correlations under duty, **50 kPa** pressure-drop, **10 °C** minimum approach, and triangular-pitch bundle-clearance constraints.
  * Reduced total annualized cost from `$2,106.88/yr` to `$468.84/yr` (`77.7%` lower than the unoptimized baseline) with `4.83 m²` area, `1,585 W/(m²·K)` overall `U`, and `13.7 kPa` pressure drop—paired with a 20-point electricity-price sensitivity sweep (`$0.05–$0.30/kWh`).

---

### Technical Stack

* **Languages:** Python, MATLAB, SQL (SQLite)
* **Libraries & Tools:** pandas, NumPy, SciPy, Matplotlib, Git/GitHub, Google Colab, VS Code, Gradescope
* **Focus Areas:** Linear Programming, Time-Series Backtesting, Statistical Analysis, Material & Energy Balances, Heat Transfer

---

### Experience & Campus Involvement

* **Undergraduate Researcher — Scott Research Group (Georgia Tech):** Building constrained optimization models in **Python (Pyomo)** to generate structured datasets supporting large-scale global and stochastic optimization research under Dr. Joseph K. Scott.
* **Undergraduate Teaching Assistant — CS 1371 (Georgia Tech):** Assisting students with introductory engineering computing in MATLAB, grading assignments, and reinforcing algorithmic problem-solving.
* **Coursework:** Material & Energy Balances (CHBE 2100), Probability (ISyE 2027), Mathmatical Proofs (MATH 2106), ChBE Thermodynamics (CHBE 2140), ChBE Fluid Mech (CHBE 3205)

---

### Let's Connect

* **LinkedIn:** [linkedin.com/in/brody-winston](https://linkedin.com/in/brody-winston)
* **Email:** Bwinston8@gatech.edu
<!---
Brody-Winz/Brody-Winz is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
