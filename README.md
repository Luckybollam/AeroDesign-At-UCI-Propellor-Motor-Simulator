# SAE Aero Propulsion Pipeline

**Picks the motor and propeller for AeroDesign @ UCI's SAE Aero Design 2026 Regular Class aircraft by simulating every motor-prop combination and ranking the ones that meet the thrust and current limits.**

Built with Python on top of PyThrust, [QMIL and QPROP](https://web.mit.edu/drela/Public/web/qprop/) (MIT's propeller design and analysis tools).

![Thrust vs. prop pitch, coloured by motor Kv](pipeline/scatter_thrust.png)
<!-- TODO: run `plot`, copy outputs/<name>/graphs/scatter_thrust.png into a docs/ folder, and commit it so this image shows -->

## Results

- Evaluated **~160,000** motor-propeller combinations and narrowed them to **9** that meet the thrust requirement within the current limit
- Answered the team's main design question: whether **2 motors** (2 x 12" props) can reach the required thrust, or the aircraft needs **4** (4 x 9")
- Matched each qualifying blade design to the closest **purchasable APC prop**, so the team has a shortlist to buy and bench-test

<!-- TODO: make these numbers match your resume exactly, and state which config (2- or 4-motor) won -->

## How it works

1. **Motor sweep:** generates a range of motor Kv values for a 4S (14.8 V, 2200 mAh) pack
2. **Prop design:** QMIL designs a family of blades at a fixed diameter
3. **Simulation:** QPROP runs every motor x prop pair at takeoff and climb, writing `results.csv`
4. **Filtering:** keeps combinations under `--max-amps` and above `--min-thrust-lbf` (per motor)
5. **Matching:** maps each qualifying design to the nearest real APC prop (same diameter, closest pitch)
6. **Analysis:** estimates runtime, battery C-rate, climb rate, top speed and cruise endurance for the top candidates
7. **Validation (in progress):** compares predictions against data from the thrust stand the team is building

All thrust, current and power numbers are per motor. The battery feeds all motors, so required C-rate = number of props x amps / Ah.

## Quick start (Windows PowerShell)

Put this folder inside your PyThrust fork (the folder that contains `pythrust/`) and run every command from there.

```powershell
python -m venv .venv ; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install -e .   # makes pythrust importable
python -m pipeline setup --qprop-exe "C:\path\to\qprop.exe" --qmil-exe "C:\path\to\qmil.exe"
python -m pipeline doctor   # fix every FAIL line before running
python -m pipeline run --config configs\2motor.txt --max-amps 60 --min-thrust-lbf 9
python -m pipeline run --config configs\4motor.txt --max-amps 60 --min-thrust-lbf 9
```

`doctor` checks packages, finds QPROP and QMIL, designs and simulates one test prop end to end, loads the PyThrust database and validates the config. Each config writes to its own `outputs/<name>/` folder.

## Commands

| Command | What it does |
|---|---|
| `doctor` | Checks the installation end to end |
| `setup` | Saves tool, data and output locations |
| `motors --count 25` | Kv sweep, writes `motors.json` |
| `props --count 25` | QMIL blade family at the fixed diameter |
| `sweep [--motors-file motors_real.json]` | QPROP on every motor x prop at takeoff and climb |
| `plot [--max-amps 60] [--heatmaps]` | Scatter plots (PNG and clickable SVG), line plots, link tables |
| `match` | Closest purchasable APC prop for each qualifying design |
| `analyze --top 10` | Flight-performance estimates for the top combinations |
| `chain` | PyThrust Kv search, then QMIL, QPROP and ranking |
| `validate --bench data\benchmark_telemetry.csv` | Compares predictions with thrust-stand data |

`--max-amps` is applied when results are read, so changing it never needs a new sweep.

## Outputs

- `outputs/<name>/graphs/`: thrust-vs-pitch scatter (click a dot in the SVG to see that combo), `links.html` table of every qualifying combo, `qualifying_combos.csv`, `real_prop_matches.csv`
- `outputs/<name>/performance/`: `top_candidates_performance.csv`, thrust-vs-airspeed plot

## Limitations

- Synthetic motors share the same resistance (R) and no-load current (Io). Use datasheet values (`--motors-file`) for real candidates.
- No battery sag, SAE power-limiter cap or motor heating, so results are likely optimistic compared with a thrust stand.
- Blade strength isn't checked, and the airfoil polar is generic, not measured.
- Flight estimates assume L/D = 8 and 15 m/s cruise by default.
- APC matching uses diameter and pitch only. A match is the closest prop to buy and test, not a guarantee of the same performance.

## Code map

| File | Role |
|---|---|
| `cli.py`, `__main__.py` | `python -m pipeline <command>` entry point |
| `settings.py` | Locates QPROP, QMIL, data and output folders |
| `doctor.py` | Environment checks and end-to-end smoke test |
| `config.py`, `defaults.py`, `units.py` | Config parsing, placeholder constants, unit conversion |
| `qprop_io.py`, `qmil_io.py` | Writes inputs, runs the executables, parses output |
| `motors.py`, `props.py`, `sweep.py` | Motor axis, prop axis and the QPROP sweep |
| `catalog.py` | Real APC model list and closest-pitch matching |
| `results.py`, `links.py`, `propfile.py` | Loads results, applies current limits, builds links |
| `plots.py`, `analysis.py` | Graphs and flight-performance estimates |
| `search.py`, `chain.py`, `validate.py` | PyThrust stage, ranking chain, bench comparison |

## Troubleshooting

| Error | Fix |
|---|---|
| `Could not find qprop.exe` | Run `setup`, or copy QPROP into `tools\qprop1.22\` |
| `QPROP produced no result for N combinations` | Run `doctor`; usually a wrong executable or a corrupted prop file |
| `ModuleNotFoundError: pythrust` | Run `pip install -e .` in the PyThrust root (only `chain` and `validate` need it) |
| `No module named pipeline` | Run from the project root, not from inside `pipeline\` |

---

Built by [Likhith Bollam](https://www.linkedin.com/in/likhith-bollam) for AeroDesign @ UCI.
