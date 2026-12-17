# Print Analysis — Windows Desktop

Print Analysis is optional. You do not need PrusaSlicer to browse, search or preview your collection.

## Requirements

- Modelarium Windows Desktop edition
- A locally installed copy of [PrusaSlicer](https://www.prusa3d.com/page/prusaslicer_424/), including `prusa-slicer-console.exe`
- A flat PrusaSlicer configuration file (`.ini`) appropriate for your printer, nozzle, material and print settings
- An STL or supported 3MF model

A minimum supported PrusaSlicer version has not been established. Use a compatible installed version with the console executable.

## Prepare your slicer profile

1. Open PrusaSlicer and choose the appropriate printer, print and filament settings.
2. Select **File → Export → Export Config** and save the `.ini` file outside your model collection.
3. Do not use **Export Config Bundle**: Modelarium requires a flat configuration.

## Analyse a model

1. Select an STL or 3MF in Modelarium and open **Print Analysis**.
2. Use **Detect slicer**, or browse to `prusa-slicer-console.exe` (commonly under `C:\Program Files\Prusa3D\PrusaSlicer\`).
3. Browse to the exported `.ini` file.
4. Enter the filament density in g/cm³, spool weight in grams, spool cost and currency. Use the weight and price of filament, excluding the empty spool.
5. Select **Analyse baseline** to slice using the configured profile without strategy overrides.
6. Select **Compare 4 strategies** to compare the four alternative presets.

## Strategy presets

| Strategy | Layer height | Walls | Infill |
| --- | ---: | ---: | ---: |
| Baseline | Profile | Profile | Profile |
| Fast | 0.28 mm | 2 | 10% |
| Balanced | 0.20 mm | 3 | 15% |
| Strength Optimised | 0.20 mm | 5 | 30% |
| Quality Optimised | 0.12 mm | 3 | 15% |

The presets modify these settings only. They are comparison heuristics, not guaranteed optimisations for any model or printer. Balanced is the reference for the Quick Read comparison.

## Interpret the results

Modelarium uses actual local PrusaSlicer output rather than a generic time formula. Estimated filament weight is derived from reported volume and your material density; estimated cost uses your spool price and filament weight. Actual print times and material usage may differ from the estimates.

The analysis assumptions card reports selected resolved baseline profile settings. PrusaSlicer can vary actual widths, speeds and toolpath decisions according to geometry, cooling, overhangs and other rules. A profile value is not necessarily the value used for every extrusion move.

Supported 3MF projects with recognised build plates are analysed plate-by-plate and combined into sequential project totals. The analysis uses the configured profile rather than assuming the original project will be sliced exactly as its author intended. Large or multi-plate projects may take longer.

Wait for all strategy runs to finish before interpreting warning counts: an unfinished strategy may temporarily show zero warnings. Review slicer warnings, such as stability or support recommendations. They are not a guarantee of a successful print. Before printing, validate the model, orientation, supports and settings in your normal slicer.

Temporary analysis geometry and G-code are created outside the source collection and are intended to be removed after processing. Print Analysis does not modify the original model or produce a print-ready file for the user.
