# Integrated Cement Energy DSS (V.2.0)

An integrated Decision Support System (DSS) for industrial energy auditing, renewable strategy optimization, and decarbonization in cement manufacturing.

## Live Interactive Demo
👉 **[Launch Interactive Web Demo](https://mahdi9473.github.io/Cement-Energy-DSS/)**

*(The web demo includes a 3-year synthetic cement plant dataset, live financial/operational sliders, NASA POWER API integration, bilingual EN/FA UI, and corrected engineering models ready for browser exploration.)*

## Core Modules & Capabilities
- **Operational & Efficiency Analytics:** Production vs. energy tracking, equipment thermal breakdown, downtime Pareto analysis, and idle/phantom-load waste cost detection.
- **Financial & What-If Simulation:** Historical energy cost structure, tariff shock scenarios, cumulative financial impact, and electricity-vs-gas break-even mapping.
- **Carbon Footprint & ISO 50001:** Carrier-level CO₂ intensity profiling (electricity, natural gas, mazut) and financial CUSUM performance tracking against an operational baseline.
- **Solar & Wind Strategy (Article 16 Compliance):** NASA POWER satellite irradiance/wind integration, FX & tariff payback heatmaps, tiered CAPEX optimization, and Invest vs. Penalty cash-flow modeling.
- **Green Cement Decarbonization:** Scope 2 electricity replacement scenarios evaluating PV sizing, self-consumption, and CO₂ reduction.
- **AI Forecasting & Executive Reporting:** 365-day production and energy demand forecasting (Random Forest Regressor) coupled with automated engineering summaries (Ollama / Llama 3.1 in the full version).

## Tech Stack
- **Full Python Application:** Python, Streamlit, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, NASA POWER API, Ollama (Llama 3.1)
- **GitHub Pages Demo:** Standalone HTML/CSS/JS (`index.html`) with interactive charts and CSV/JSON export
