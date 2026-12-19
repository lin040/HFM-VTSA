# HFM-VTSA · Onboard CO₂ capture and temporary MOF storage

Open [HFM-VTSA.ipynb](HFM-VTSA.ipynb) in Google Colab and select **Runtime → Run all**. All inputs are embedded. The notebook checks the simulation and exports `HFM-VTSA_Results.zip` with 48 CSV files and Figures 2–5 and 7 (600 dpi).

S4 uses empirical energy estimates. S5 evaluates reversible isothermal compression of the full CO₂ stream. Both describe modeled onboard capture with temporary storage.

Inputs include [EPA FTP-75, HWFET and US06](https://www.epa.gov/vehicle-and-fuel-emissions-testing/dynamometer-drive-schedules), a synthetic WLTC-R profile and [MOF storage data](https://doi.org/10.1016/j.xcrp.2023.101467) ([Table 1S](https://assets-eu.researchsquare.com/files/rs-2269164/v1/b4260a1de50a2150517b4de1.pdf)).

Tested with Python 3.12, NumPy 2.3.5, pandas 2.2.3 and Matplotlib 3.10.8.
