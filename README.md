# Workout & Calorie Progress Logger
**Course:** Introduction to Python Programming (DBTE7556) | CA4 Project  
**Student:** Farhaz Fazil (PNR: 26030321011)

## Required Packages
- Python 3.x
- `gradio` (for the web interface)
- `json` and `os` (built-in Python standard libraries)

## How to Launch the Application
1. Open `DBTE7556_Workout_Calorie_Logger_Gradio.ipynb` in Google Colab (or run the Python script locally after running `pip install gradio`).
2. Run **Cell 1** (`!pip install -q gradio`) to install Gradio.
3. Run **Cell 2** to start the app and open the `.gradio.live` link.
4. In **Tab 1 (Session & Entries)**, enter your date, weights, and daily calorie goal, then click **Initialize Session**.
5. Add exercises and meals, enter a **Session ID** (e.g., `SES-20261204-01`), and click **Calculate & Save Session**.

## How to Open a Saved Record
1. Restart the application (re-run Cell 2 in Google Colab).
2. Switch to **Tab 2 (Load Saved Record)**.
3. Enter the saved Session ID (e.g., `SES-20261204-01`) and click **Load Record** to view the saved exercises, meals, and summary.
