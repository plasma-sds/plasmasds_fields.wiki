The examples below build on each other: run them in order in one session (or one notebook). They use the public example data, which `plasmasds_utility` downloads on first use (see [[Installation]]). All lengths are in metres, times in seconds and densities in m⁻³.

* [W7-X density map](#w7-x-density-map)
* [Editing the density profile](#editing-the-density-profile)
* [Generic background profile](#generic-background-profile)
* [Gaussian filaments](#gaussian-filaments)
* [Sine wave](#sine-wave)
* [Slices and animations](#slices-and-animations)
* [HESEL output](#hesel-output)

## W7-X density map

Load a Poincaré section from the field-line tracer, select the edge region, label the island points, assign densities from a radial profile, and interpolate onto a regular (R, Z) grid.

```python
import numpy as np
from plasmasds_utility import DataClient

from plasmasds_fields.w7x.poincare import (load_w7x_flux_surfaces,
                                           plot_w7x_flux_surfaces,
                                           filter_surfaces_by_range,
                                           label_surfaces,
                                           plot_w7x_island_types)
from plasmasds_fields.w7x.fields import (add_density, extract_points,
                                         make_regular_density_field)
from plasmasds_fields.tools.interpolate import ProfileInterpolator1D
from plasmasds_fields.tools.plot import contour_field

data = DataClient("plasmasds_fields")
surfaces = load_w7x_flux_surfaces(
    data.get("test_dataset/test_poincare.xml", private=False))
profile = np.loadtxt(data.get("test_dataset/test_profile.txt", private=False))

# the full Poincaré section
plot_w7x_flux_surfaces(surfaces, aspect=True)

# the edge region, with island and non-island points labelled
surfaces = filter_surfaces_by_range(surfaces, r_range=[6.1, 6.3],
                                    z_range=[-0.2, 0.2])
surfaces = label_surfaces(surfaces)
plot_w7x_island_types(surfaces, ["non-island", "island outer", "island inner"],
                      r_range=[6.1, 6.3], z_range=[-0.2, 0.2], legend=True)

# each surface (and each side of an island) gets the profile density at its radius
density_function = ProfileInterpolator1D(profile[0], profile[1])
surfaces = add_density(surfaces, density_function)

# scattered points, then a regular grid with 0.5 mm spacing
points = extract_points(surfaces)
R, Z, density = make_regular_density_field(points["r"], points["z"],
                                           points["density"])
contour_field(R, Z, density, levels=100)
```

`make_regular_density_field` returns the 1-D axes `R` (NR) and `Z` (NZ) and the field with shape (NZ, NR). `contour_field` also plots the scattered points directly: `contour_field(points["r"], points["z"], points["density"])`. How the islands are labelled is described in [[Magnetic islands]].

Other selections of the surfaces:

* `filter_surfaces_by_type(surfaces, point_types=[0])`: only the non-island points
* `filter_surfaces_by_radius(surfaces, R_range=[6.2, 6.25])`: surfaces by the R of their fit at Z = 0
* `filter_surfaces_by_error(surfaces, error_range=[0, 0.005])`: surfaces by fit error
* `filter_surfaces_by_density(surfaces, density_range=[1e18, 1e19])`: surfaces by assigned density (in `plasmasds_fields.w7x.fields`)

## Editing the density profile

`ProfileInterpolator1D` interpolates the profile linearly and extrapolates linearly outside its datapoints. Datapoints can be corrected or added before the densities are assigned; `reset` restores the original data.

```python
density_function = ProfileInterpolator1D(profile[0], profile[1])

# raise the datapoint closest to R = 6.2 m, and extend the profile inwards
density_function.correct_datapoints(6.2, 3e19)
density_function.add_datapoints(6.05, 4.5e19)
density_function.show()            # current and original datapoints

surfaces = add_density(surfaces, density_function)

density_function.reset()           # back to the original profile
```

## Generic background profile

Without a Poincaré section, `create_2d_profile` gives a density that is uniform in Z and follows a tanh ramp in R across the last closed flux surface:

```python
from plasmasds_fields.models.profilegen import create_2d_profile

R_gen, Z_gen, background = create_2d_profile(R0=0, R1=0.2, Z0=0, Z1=0.3,
                                             edge_value=2e19, SOL_value=0.2e19,
                                             g=20, R_LCFS=0.1)
contour_field(R_gen, Z_gen, background)
```

The field has shape (NR, NZ); `contour_field` and the motion generators detect the layout from the axis lengths.

## Gaussian filaments

`perturbation_gaussian` adds travelling Gaussian filaments to a background field, one frame per time step. Each filament has a trajectory, one (R, Z) position per frame; `None` or NaN means the filament is absent in that frame.

```python
from plasmasds_fields.models.motion import perturbation_gaussian

nt = 40
dt = 1e-6
# two filaments moving outwards on the W7-X density map, the second one
# starting 10 frames later
r_trajectory = [np.linspace(6.20, 6.26, nt),
                [None] * 10 + list(np.linspace(6.19, 6.24, nt - 10))]
z_trajectory = [np.linspace(-0.05, 0.05, nt),
                [None] * 10 + list(np.full(nt - 10, -0.1))]

filaments = perturbation_gaussian(R, Z, density, dt,
                                  r_trajectory, z_trajectory,
                                  perturbation_fwhm=0.01,
                                  perturbation_ampl=5e18,
                                  file="filaments.h5")
```

`perturbation_fwhm` and `perturbation_ampl` are either scalars or per-filament, per-frame lists indexed like the trajectories. The result is a dictionary with `"R"`, `"Z"`, `"t"` and `"field"` of shape (Nt, NR, NZ). With `file`, it is also written to HDF5; pass `return_array=False` to keep only the file. Read a saved file back with:

```python
from plasmasds_fields.models.motion import import_density_field

filaments = import_density_field("filaments.h5")
```

## Sine wave

`perturbation_sine` travels a sine wave along Z around a centre line in R, and flattens the density between the centre line and the displaced wave:

```python
from plasmasds_fields.models.motion import perturbation_sine

# a parabolic centre line through R = 6.24 m at Z = 0
centre_line = 6.24 - 0.5 * Z**2

wave = perturbation_sine(R, Z, density, dt=1e-6, nt=40,
                         r_trajectory=centre_line,
                         perturbation_speed=2e3,
                         perturbation_wavelength=0.1,
                         perturbation_ampl=0.005)
```

`r_trajectory` is one R value per Z grid point, or a scalar for a straight vertical line. Positive speeds travel towards larger Z.

## Slices and animations

`slice_field` plots one 2-D slice of a time-dependent field: a snapshot (`at_t`), or the time evolution at a fixed R (`at_r`) or Z (`at_z`). `animate_field` writes a GIF of up to four fields side by side. Both detect the axis layout, (t, R, Z) from the motion generators or (t, Z, R) from HESEL, from the axis lengths.

```python
from plasmasds_fields.tools.plot import slice_field, animate_field

slice_field(filaments["R"], filaments["Z"], filaments["t"], filaments["field"],
            "Filaments", at_t=20, time_resolution="us", cbar_label="n [m^-3]")
slice_field(filaments["R"], filaments["Z"], filaments["t"], filaments["field"],
            "Filaments", at_z=0.0, time_resolution="us", cbar_label="n [m^-3]")

animate_field(wave["R"], wave["Z"], wave["t"],
              [filaments["field"], wave["field"]],
              "Perturbations", ["n [m^-3]", "n [m^-3]"], "perturbations.gif",
              time_resolution="us")
```

With `time_resolution="us"`, `at_t`, `t_range` and the time labels are in µs. Pass `axis_order` (e.g. `["t", "R", "Z"]`) when the axis lengths are ambiguous, for example on a square grid.

## HESEL output

`HESEL` opens a HESEL output file and reads the R, Z and time axes; fields are read lazily, section by section, so large files are not loaded at once.

```python
from plasmasds_fields.models.hesel import HESEL, expand_hesel

with HESEL("hesel_output.h5") as hesel:
    # density for (up to) the first 100 time steps, all R and Z; axes (t, Z, R)
    t = hesel.time_axis[:100]
    n = hesel.extract_field("density", t_range=[t[0], t[-1]])

    # add 20 SOL samples on the high-R side and stack two periods along Z
    n_exp, R_exp, Z_exp = expand_hesel(n, hesel.R_axis, hesel.Z_axis,
                                       n_z=2, n_sol=20)

animate_field(R_exp, Z_exp, t, n_exp, "HESEL density", "n [m^-3]",
              "hesel_density.gif", time_resolution="us")
```

`extract_field` reads `"density"`, `"electron_temperature"` or `"ion_temperature"`. Each range is None (the whole axis), a scalar (the nearest sample; that axis is dropped) or `[min, max]`.
