# Sprint 4 Retrospective

## 🎨 UX Decisions
* **Caching (`@st.cache_data`):** Implemented on database queries to ensure fast load times.
* **Screener Presets:** Utilized Streamlit session state to allow users to auto-fill sliders.
* **Chart Responsiveness:** Ensured Plotly charts resize fluidly without overflowing.

## ⚠️ Data Edge Cases Discovered
* **Missing Data (NaNs):** Handled edge cases for companies with fewer than 10 years of data.
* **Zero Results in Screener:** Added a warning message for extreme slider values.
* **Broken URLs (404s):** Implemented error-handling in the Annual Reports screen.

## ⚡ Performance Findings
* The SQLite backend paired with Streamlit caching scales exceptionally well for 100 companies.
* Valuation module execution takes less than 1 second to run and export the required CSV and Excel files.
