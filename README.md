# Modelarium 3D Model Library

**Rediscover your 3D printing collection.**

Modelarium is a free, local-first visual catalogue for your existing 3D-printing files. Browse models by thumbnail, explore your folder hierarchy, search for files and inspect geometry without having to reorganise your collection.

![Modelarium gallery with 421 models, 5,549 files and 11 GB of library content](images/01-gallery.webp)

*An example real-world library in Modelarium v0.4.4 for Windows.*

## Get Modelarium

- **Windows Desktop edition** — full-featured edition, including optional Print Analysis. [Download Windows x64](https://github.com/BruceVFS/Modelarium/releases/download/v0.4.4/Modelarium-v0.4.4-Windows-x64.zip) | [Release notes](https://github.com/BruceVFS/Modelarium/releases/tag/v0.4.4).
- **[Launch the Web edition](https://www.faceless.co.za/modelarium/)** — use a supported desktop browser, without installing Modelarium.

**Public beta — v0.4.4.** Windows Desktop is now available for download. Feedback is welcome.

## Features

- Visual catalogue of an existing folder-based library
- Search and file-type filtering
- STL and 3MF previews and interactive 3D viewing
- Associated model files and images, including ZIP packages
- Possible duplicate detection (normalised filename and exact byte size; not a content comparison)
- Windows Desktop: source-folder and file access through Explorer
- Windows Desktop: optional local PrusaSlicer-based Print Analysis, estimated print time, filament use, material cost and strategy comparison

## Explore Modelarium

### Keep related files together

One model collection can contain geometry, cover images and ZIP packages. Browse individual files without changing your existing folder structure.

![House Keyrings collection with STL, 3MF, PNG and ZIP files](images/10-mixed-file-collection.webp)

### Inspect models in 3D

Rotate, zoom and pan an expanded STL or supported 3MF preview before opening your usual slicer.

![Expanded 3D preview of the Circuit Tower Lamp Shade](images/03-expanded-viewer.webp)

### Compare print strategies locally

Optional Windows Desktop Print Analysis uses your installed PrusaSlicer and an exported profile. Compare estimated time, filament and material cost for Fast, Balanced, Strength Optimised and Quality Optimised strategies against your baseline.

![Completed baseline and four-strategy comparison](images/05-strategy-comparison.webp)

See the resolved profile settings and a quick comparison against Balanced. Review slicer warnings before choosing settings.

![Analysis settings and strategy insights](images/08-analysis-insights.webp)

*Illustrative results from conventional slicing of the Circuit Tower model with PrusaSlicer 2.9.6; not a vase-mode analysis or measured print results. Estimates depend on the model, profile and material inputs. PrusaSlicer is installed separately.*

### Choose your preferred appearance

Both dark and light themes are available.

![Modelarium light theme and associated model files](images/06-light-theme.webp)

## Getting started

1. Open Modelarium Desktop, or launch the Web edition in desktop Chrome or Edge.
2. Select the root folder containing your model collection. Grant folder access if the browser prompts you.
3. Allow the library scan and previews to complete.
4. Browse the gallery, navigate folders or search for a model.
5. Select a model to inspect its preview and associated files.

Start with a small test folder if you are unfamiliar with the application.

## Requirements

- Windows Desktop edition: Windows x64, with Microsoft Edge WebView2 Runtime. Windows 11 is the tested environment. Initial setup may need internet access to install WebView2.
- Web edition: desktop Chrome or Edge with local folder access. Firefox and Safari are not supported targets for the current browser-based folder workflow.
- PrusaSlicer: **not required for the catalogue**. Required only for optional Print Analysis in the Windows Desktop edition.

See the [User guide](docs/USER-GUIDE.md) and [Print Analysis guide](docs/PRINT-ANALYSIS.md).

## Privacy and file safety

Your selected collection remains on your device. Modelarium is designed to read source files without renaming, moving, overwriting or deleting them. The catalogue does not require a cloud database or a Modelarium account. See [Privacy and file safety](docs/PRIVACY.md).

## Current limitations

- ZIP files are catalogued as associated packages; archive contents are not inspected.
- Scans and generated thumbnails are not persistently cached between sessions. Refresh the catalogue when files change.
- Grouping is folder-based; manual regrouping is not available.
- Possible duplicates are suggestions for review, not proof that files are identical.
- Print Analysis is optional and Windows Desktop-only.

See [release notes](CHANGELOG.md) for details.

## Feedback

Use [GitHub Issues](https://github.com/BruceVFS/Modelarium/issues) to report bugs or suggest improvements. Please do not attach private model files or screenshots containing personal paths or confidential designs.

This repository distributes Modelarium builds and public documentation. It is not the application source-code repository. Free availability does not imply an open-source licence. See the [Modelarium freeware licence](LICENSE.md). Third-party components retain their own licences; applicable notices are included in the desktop distribution.
