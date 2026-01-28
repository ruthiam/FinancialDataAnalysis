# 🛡️ Market Risk Monitoring - Phase 1

## How to Run
I've added a special wrapper so you can run this app however you like!

1.  **Directly**: Just click the **"Play" button** in VS Code (top right) or double-click `run_app.bat`.
2.  **Command Line**: Run `python app.py` or the standard `streamlit run app.py`.

## Quick Start
1.  **Install Dependencies** (only needed once):
    ```bash
    pip install -r requirements.txt
    ```

2.  **Launch**:
    ```bash
    python app.py
    ```

3. **Export Data**:
   The data is automatically exported to `data/market_data.csv` on the first run. You can also manually trigger an export via the sidebar button.

## Project Structure
- `app.py`: Main Streamlit application.
- `requirements.txt`: Python package dependencies.
- `data/`: Directory where the exported CSV is stored.
- `README.md`: Project documentation.
