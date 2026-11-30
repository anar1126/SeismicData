# SeismicData (`CC` Network — Mount St. Helens)

> **Fork Note:** This repository is a fork of [`CHIGHT-USGS/SeismicData`](https://github.com/CHIGHT-USGS/SeismicData).

> **Disclosure:** main.ipynb file is developed using a Gemini AI model.

A Google Colab notebook (`main.ipynb`) and MiniSEED dataset (`SEP01.mseed`, `SEP02.mseed`, `SEP03.mseed`) for ingesting seismic waveform data, storing normalized records in SQLite (`seismic_data.db`), and rendering metadata, station locations, and helicorder waveform plots.

## Repository Structure

- `main.ipynb` — End-to-end Google Colab workflow for data ingestion, SQLite storage, station metadata enrichment, and visual reporting.
- `SEP/` — Input USGS MiniSEED files (`SEP01.mseed`, `SEP02.mseed`, `SEP03.mseed`).
- `.gitignore` — Ignores local artifacts, temporary files, and database files as configured.

## What `main.ipynb` Does

1. **Reads MiniSEED Files Into ObsPy Streams:** Loads all MiniSEED files (`SEP/SEP01.mseed`, `SEP/SEP02.mseed`, `SEP/SEP03.mseed`) into a dictionary of ObsPy `Stream` objects and pairs station metadata from IRIS/EarthScope FDSN for Cascade Volcano Observatory (`CC`) stations (`SEP`, `HOA`, `SUG`).
2. **Stores Normalized Records in SQLite:** Writes metadata and waveform samples into `seismic_data.db` using batch inserts (`executemany`).
3. **Displays the Report & Visualizations:**
   - **Text Metadata Section:** Summarizes files, trace counts, SEED IDs, sampling rates, UTC time windows, and sample counts queried from SQLite.
   - **Side-by-Side Table & Map:** Pairs a scrollable per-trace metadata table on the left with an interactive Esri World Street Map showing station markers and popups on the right.
   - **3×2 Helicorder Waveform Grid:** Plots detrended, segmented helicorder charts directly from SQLite sample rows across the `SEP` files.

## Running in Google Colab

1. Open `main.ipynb` in Google Colab (or clone `https://github.com/anar1126/SeismicData.git` and open `main.ipynb`).
2. Install or verify dependencies (`obspy`, `pandas`, `numpy`, `matplotlib`, `folium`) if not already present in the runtime.
3. Run the cells in order so `seismic_data.db` is populated before generating the report and plots.