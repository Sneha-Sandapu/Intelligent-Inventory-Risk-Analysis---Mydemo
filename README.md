# Intelligent Inventory Risk Alerting (BD-Pulse Inspired)

This project is a Proof of Concept (POC) for an intelligent inventory risk alerting system, inspired by BD-Pulse. It aims to project inventory levels, detect potential shortages (MSTN) and excesses (ESTN), and perform Root Cause Analysis (RCA) over a 12-week projection horizon.

## Project Structure

The project is divided into two main components:

### 1. Backend (`bd-pulse-backend`)
A Python-based projection engine and rules engine that generates and analyzes supply chain data.
- **`generate_synthetic_data.py`**: Generates synthetic supply chain data (forecasts, orders, inventory, supply plans) for testing the projection model.
- **`inventory_projection_poc.py`**: The core projection engine. It calculates week-by-week inventory levels, determines Maximum Stock target (ESTN) and Minimum Stock target (MSTN) deviations, and prioritizes alerts based on persistence and severity. Outputs results into CSV and a comprehensive Excel dashboard (`pulse_pivot.xlsx`).
- **`rca_rules_engine.py`**: Computes Root Cause Analysis (RCA) summaries for triggered alerts, helping planners understand why a shortage or excess is occurring.

**Requirements:**
- Python 3.x
- `pandas`
- `numpy`
- `openpyxl`

### 2. Frontend (`bd-pulse-frontend`)
A modern web application built with React and Vite to visualize the inventory projections and alerting data.
- **Tech Stack**: React 18, Vite, Recharts (for data visualization).
- Provides an interactive dashboard to view network overview, stockout/excess alerts, and dynamically generated charts.

**Requirements:**
- Node.js (v16+)
- `npm` or `yarn`

## Getting Started

### Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd bd-pulse-backend
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy openpyxl
   ```
3. Generate synthetic data:
   ```bash
   python generate_synthetic_data.py
   ```
4. Run the projection engine:
   ```bash
   python inventory_projection_poc.py
   ```
   *This will generate `synthetic_data.csv`, `final_projection_results__aligned.csv`, `pivot_visualization.csv`, and `pulse_pivot.xlsx` in a `generated_data` folder.*

### Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd bd-pulse-frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## Features
- **12-Week Projection**: Forecasts inventory health based on current on-hand quantities, planned/confirmed supplies, and demand forecasts.
- **Prioritized Alerting**: Flags critical, high, medium, and low risks for both stockouts (MSTN) and excess inventory (ESTN), generating priority alerts (P1, P2, P3).
- **RCA Engine**: Automatically identifies the root causes of supply chain disruptions via an intelligent rule-based approach.
- **Excel Export**: Generates a detailed multi-sheet Excel report combining Network Overview, Transposed Views, Planner Triage Views, and localized Alert Tables.
- **Interactive Dashboard**: A React-based interface to easily triage active supply chain alerts and visualize data trends.
