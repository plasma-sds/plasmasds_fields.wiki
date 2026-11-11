**plasmasds_fields** generates and renders plasma field and magnetic geometry inputs for the synthetic diagnostics of the Plasma Synthetic Diagnostics Suite (plasma-sds). It also handles complex output fields and synchronises them with the original input fields.

> **Status:** early development (alpha); the interface may still change between releases.
> It runs on Linux and Windows with Python 3.11 or newer.

```bash
pip install plasmasds_fields
```

## Pages

* [[Installation]]: installing from PyPI, the development version, an editable install, and the example data
* [[Usage examples]]: W7-X density maps, profiles, moving perturbations, HESEL output and plotting
* [[Magnetic islands]]: how the island points of a Poincaré section are labelled
* [[Functions]]: every public function and class, with its inputs, outputs and errors

## Package structure

| Module | Contents |
|---|---|
| `plasmasds_fields.w7x.poincare` | W7-X Poincaré flux surfaces: loading field-line tracer results, selecting surfaces, labelling island and non-island points, plotting |
| `plasmasds_fields.w7x.fields` | Density allocation on the flux surfaces, and conversion to scattered and regular 2-D density fields |
| `plasmasds_fields.tools.interpolate` | `ProfileInterpolator1D`: a 1-D profile interpolator with editable datapoints |
| `plasmasds_fields.tools.plot` | Contour plots, slices and GIF animations of 2-D and time-dependent (R, Z) fields |
| `plasmasds_fields.models.hesel` | Reading and extending HESEL simulation output |
| `plasmasds_fields.models.motion` | Time-dependent perturbations of 2-D fields (Gaussian filaments, sine waves), with HDF5 output |
| `plasmasds_fields.models.profilegen` | Generic 2-D background density profiles |

## Links

* [README](https://github.com/plasma-sds/plasmasds_fields#readme): overview, development workflow and the release process
* [Changelog](https://github.com/plasma-sds/plasmasds_fields/blob/master/CHANGELOG.md): changes in each release
* [PyPI](https://pypi.org/project/plasmasds_fields/): released versions
* [Issues](https://github.com/plasma-sds/plasmasds_fields/issues): bug reports and planned work
