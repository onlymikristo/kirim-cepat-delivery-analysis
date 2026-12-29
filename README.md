# Kirim Cepat Logistics — Last-Mile On-Time Delivery Analysis (Q3 2026)

Reproducible operational analysis evaluating whether Kirim Cepat's Q3 2026 on-time delivery drop represents a statistically defensible structural shift or normal weekly noise, and isolating the root cause to support management action.

---

## Key Findings
* **Confirmed Structural Shift in Surabaya (Week 8+):** Using a statistical process control **p-chart** anchored to Weeks 1–7 (`74.17%` baseline), Surabaya's weekly on-time delivery rate breached the $-3\sigma$ Lower Control Limit (~`68.5%`) for **6 consecutive weeks** (Weeks 8–13, `54.8%–58.7%`).
* **Isolated to One Partner (Antar Jaya):** In Surabaya, Antar Jaya's on-time rate fell by **40.84 percentage points** (`95% CI: [-44.13, -37.55] pp`, $p < 0.0001$) from `75.79%` to `34.95%`, and average delivery time slowed by **+31.27 minutes** (`95% CI: [29.00, 33.53] min`), shifting from ~21 minutes early to ~10.5 minutes late. Kilat Express (`~74%`) and Mitra Kirim (`~70%`) remained stable in Surabaya.
* **Bandung Week 5 Was a One-Off Shock:** Bandung dropped to `33.6%` in Week 5 across all three couriers simultaneously before rebounding to `75.1%` in Week 6—indicating a transient local event rather than a partner-specific breakdown.
* **Recommendation:** Audit **Antar Jaya's Surabaya operations** and temporarily reallocate Surabaya volume to **Kilat Express** and **Mitra Kirim** rather than adding city-wide fleet.

---

## Repository Structure
```text
kirim-cepat-delivery-analysis/
├── .gitignore
├── README.md
├── requirements.txt
├── decision_brief.md
├── data/
│   ├── data_dictionary.md
│   └── kirim_cepat_delivery_events.csv
└── notebooks/
    └── kirim_cepat_analysis.ipynb
```

---

## Analytical Definitions
1. **On-Time Delivery:** Order has a delivery scan and `actual_time <= promised_time` (`delay_min <= 0`, strict SLA with 0-minute grace window).
2. **Missing Delivery Scans (`actual_time` blank):** Counted as **not on time** in the primary KPI and tracked separately (`1.34%` of orders), with a scanned-only sensitivity check reported in the notebook.
3. **Week Assignment:** Assigned by `promised_time` into Monday–Sunday calendar weeks starting **Monday, 1 June 2026** (Weeks 1–13).

---

## How to Run

### Option 1: Local VS Code / Jupyter
1. Clone the repository and navigate into the project root:
   ```bash
   git clone <repo-url>
   cd kirim-cepat-delivery-analysis
   ```
2. Create an environment and install dependencies:
   ```bash
   python -m venv .venv
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   # Linux/macOS/WSL:    source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Open `notebooks/kirim_cepat_analysis.ipynb` in VS Code, select your Python kernel, and click **Restart** -> **Run All**.

### Option 2: Google Colab
1. Upload `notebooks/kirim_cepat_analysis.ipynb` and `data/kirim_cepat_delivery_events.csv` to your Colab session (the first code cell automatically resolves both `data/kirim_cepat_delivery_events.csv` and `./kirim_cepat_delivery_events.csv`).
2. Click **Runtime** -> **Restart session and run all**.
