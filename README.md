# Ephys Trace Exporter

A browser app for viewing, measuring and exporting electrophysiology recordings. Open LabChart (`.adibin`) or AxoGraph X (`.axgx`) files, measure EPSCs, and save the window as an editable SVG for Affinity Designer or Illustrator.

It is a single HTML file with no install, build step or server. Your recordings are read in the browser and never uploaded.

## Use it

Download [`index.html`](index.html) and open it in a recent version of Chrome, Edge, Firefox or Safari. Then drop files onto the page, or press **Open files…**. A synthetic paired-pulse recording is loaded until you open your own.

## Supported files

| Format | Extension | Notes |
| --- | --- | --- |
| LabChart binary | `.adibin` | In LabChart, use **File › Export… › Binary**. Native `.adicht` files can't be read directly. |
| AxoGraph X | `.axgx`, `.axgd` | Each data column becomes a sweep. Currents are shown in pA or nA and voltages in mV where that reads better. Old-style AxoGraph files must be re-saved from AxoGraph X. |

## Features

### Traces page

- **View:** scroll and zoom through long recordings, with an overview strip. Peak-preserving decimation keeps fast events visible.
- **Baseline subtraction:** subtracts the mean of a window you choose.
- **Sweeps:** type ranges such as `1-10, 14` to average them or show them. You can overlay several coloured averages, with the individual sweeps greyed out behind them.
- **Current analysis:** name Baseline, Drug 1 and Drug 2 sweep sets. The app reports, for each condition:
  - the peak of the average
  - % of baseline and % modulation
  - the mean of the sweep peaks
  - the paired-pulse ratio, when a second pulse window is set
  - a plot of the peak of every sweep
- **Decay measurements:** weighted τ from a biexponential fit, charge-to-peak ratio (Q/peak), and t₅₀.
- **Export:**
  - **SVG** sized in millimetres, with named layers, a scale bar (100 ms × 100 pA by default), optional axes and a legend
  - **CSV** at full resolution for the current window
- **Tables:** results can be copied straight into Excel, Prism or Sheets.

### Analysis page

- Group values from many recordings into experiments: one column per group, one row per recording.
- Send results from the Traces page with **Add to Analysis page**, or paste a block from Excel or Prism.
- Graph the values as bars with points, points with mean, or paired lines, with mean ± SEM or SD.
- Save the graph as SVG and the table as CSV.
- Experiments are kept in your browser's local storage, so they stay on that computer and that browser.

## Controls

| Where | Input | Action |
| --- | --- | --- |
| Plot | Drag | Zoom to the selection |
| Plot | Pinch or Ctrl-scroll | Zoom |
| Plot | Shift-scroll or sideways scroll | Pan |
| Plot | Double-click or `0` | Fit the whole recording |
| Plot (focused) | `←` `→` | Pan |
| Plot (focused) | `+` `−` | Zoom |
| Anywhere | `,` / `.` | First or last sweep |
| Anywhere | `Tab` / `Shift-Tab` | Next or previous sweep |
| Anywhere | `Space` / `Shift-Space` | Add or remove the next sweep in the stack |
| Anywhere | `Enter` | Show all sweeps |

The sweep keys work whenever you aren't typing in a box. They can be switched off in the sidebar.

## Methods

These definitions are also printed under each results table and saved with every CSV.

- **Baseline:** the mean of the baseline window.
- **Peak:** the largest deflection from the baseline in the measurement window, found on a 0.3 ms running mean. You can set the direction to inward, outward or automatic.
- **Weighted τ:** τw = (A_f·τ_f + A_s·τ_s) / (A_f + A_s), from a biexponential fit from the peak to the end of the window. The fit uses a grid search and then Nelder–Mead on log τ, with the amplitudes solved exactly and kept non-negative. When one exponential describes the decay, τw equals that single τ.
- **Q/peak:** the charge (area under the trace) over a set time after the peak, divided by the peak.
- **t₅₀:** the time from the peak until the trace first falls to 50% of the peak, interpolated between samples.
- **Paired-pulse ratio (PPR):** the pulse 2 peak divided by the pulse 1 peak of each condition's average.
- **% of baseline:** each condition's average peak divided by the Baseline average's peak. % modulation is 100 − % of baseline.

## Privacy

- Data files are read with the browser's File API and never leave your computer.
- The only network request is for the IBM Plex fonts from Google Fonts. Without them, the page falls back to system fonts.

## Development

Everything is in `index.html`. The file reading, measurement and export code is in two pure modules, `TraceCore` and `AnCore`. In a browser they attach to `window`; under Node they export themselves as CommonJS modules, so you can test them without a browser.

## License

[MIT](LICENSE)
