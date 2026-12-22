# Interactive Geographic Data Visualization: ArcGIS + D3.js

Information Visualization practical work: extending the one-file ArcGIS Maps SDK + D3.js dashboard.

- **Live site:** https://benarmasnadir.github.io/tp-arcgis-d3/
- **Real-data view (Task 10):** https://benarmasnadir.github.io/tp-arcgis-d3/?data=india
- **Data check page (Task 10):** https://benarmasnadir.github.io/tp-arcgis-d3/data-check.html

All HTML, CSS and JavaScript for the application are in a single file, [`index.html`](index.html), as the TP requires.
The written answers (Task 6 question, Task 9 justification table and zero-baseline explanation, Task 10 question)
are in the **Report** section at the bottom of the page.

## Files

| File | Role |
|---|---|
| `index.html` | The dashboard (Tasks 1 to 10 and the report). |
| `data-check.html` | Test page for Task 10: loads the Kaggle CSV with `d3.csv`, checks it, aggregates it with `d3.rollup`, prints the array pasted into `index.html`. |
| `data/Unemployment_Rate_upto_11_2020.csv` | Original Kaggle file, used only by the test page. |

## What was done

| Task | Implementation |
|---|---|
| 1. Extend the dataset | Added **Batna** and **Tizi Ouzou** (city-centre coordinates, illustrative values, labelled as such). |
| 2. Colours | `d3.scaleOrdinal(d3.schemeTableau10)`: the same colour for a wilaya in the map, bar, pie, scatter and dot plot. The selection gets a thick contrasting outline, and the other marks are dimmed. |
| 3. Pie chart | `d3.pie()` + `d3.arc()`, wilaya colours, click to select. Limited to 7 slices + "Other" (Task 9 rule), with a legend that names each slice. |
| 4. Bar chart | Follows the dropdown (population or unemployment), axis labels, value labels, readable names (rotated, or horizontal bars when space is short). |
| 5. Linked selection | `selectWilaya()` / `updateSelection()` highlight the marker, slice, bar, scatter point and dot-plot row, and update the message in every panel. Selecting in a chart moves the map. `Esc` clears. |
| 6. Fisheye lens | Rectangular Cartesian fisheye (Sarkar and Brown): frame follows the pointer, `F` / checkbox toggle, sliders for d, width and height. Only markers move; leader lines point to the true positions; labels only inside the lens; `requestAnimationFrame` throttling; stored coordinates never changed. Hold **Shift** to freeze the lens and click a magnified marker. |
| 7. Screen and perception | Measures size, DPR, pointer, colour scheme and reduced motion (status line). Visual-angle sizing (`degToPx`): 14 px labels, marker radius 0.3° to 1.2°, 44 px targets on touch. Area on a `d3.scaleSqrt` with a minimum radius. Three layout tiers (wide / medium / compact; compact = stacked, horizontal bars, no pie). Debounced redraw on resize, tick count scales with width. Dark basemap and palette. Reduced motion means 0 ms transitions. Text contrast ≥ 5.2:1 (computed). |
| 8. Adaptive zoom | Fits the data extent (+30%) on start, on resize and on dataset change. `minZoom = floor(zFit) - 1`, `maxZoom = 10`, rotation off, panning restricted to the country (bonus). Pan only if the target is in the central 60%, otherwise zoom in by at most one level. 600 ms ease-in-out, no animation under reduced motion. |
| 9. Charts by data type | Scatter plot (log x when max/min > 10, median quadrants, labels for the selection and the extremes), sorted Cleveland dot plot, map toggle "Colour by: wilaya / unemployment" with a sequential scale and a legend with 3 reference circles. |
| 10. Real Kaggle data | *Unemployment in India* (CMIE, 2020): 27 states, mean of the monthly values. Dataset selector at the top of the page (or `?data=india`). |

## Data sources

- **Algeria**: illustrative teaching values, not official statistics. Coordinates are approximate city centres.
- **India**: Gokul Raj Kuppan, *Unemployment in India*, Kaggle,
  https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india, file `Unemployment_Rate_upto_11_2020.csv` (v5).
  Original source: CMIE (Centre for Monitoring Indian Economy), https://unemploymentinindia.cmie.com/. Year 2020 (January to October).
  Licence on Kaggle: "Other (specified in description)". The employed count stands in for population.
  Data issues found and fixed: duplicated `Region` header, leading spaces in headers, swapped longitude/latitude columns, missing months for 2 states.

## Run locally

Open the folder in VS Code and use **Live Server** on `index.html`, or run `python -m http.server` and open
http://localhost:8000. An internet connection is needed for the ArcGIS SDK, D3.js and the basemap.

## References

Bertin (1967); Cleveland and McGill (1984); Mackinlay (1986); Stevens (1957); Treisman and Gelade (1980); Healey and Enns;
Ware, *Information Visualization: Perception for Design*; Furnas (1986); Sarkar and Brown (1992); Shneiderman (1996);
Heer and Robertson (2007); Tufte (1983); Munzner (2014); Machado, Oliveira and Fernandes (2009) for the colour-vision simulation.
