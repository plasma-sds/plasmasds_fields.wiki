Reference of the public functions and classes of plasmasds_fields, generated from their docstrings (version 0.1.0). All lengths are in metres, times in seconds and densities in m⁻³. Worked examples are in [[Usage examples]].

* `plasmasds_fields.w7x.poincare`
  * [`Points`](#points)
  * [`FluxSurface`](#fluxsurface)
  * [`Range`](#range)
  * [`load_w7x_flux_surfaces`](#load_w7x_flux_surfaces)
  * [`box_plot_coordinates`](#box_plot_coordinates)
  * [`plot_w7x_flux_surfaces`](#plot_w7x_flux_surfaces)
  * [`filter_surfaces_by_range`](#filter_surfaces_by_range)
  * [`label_surfaces`](#label_surfaces)
  * [`filter_surfaces_by_type`](#filter_surfaces_by_type)
  * [`filter_surfaces_by_radius`](#filter_surfaces_by_radius)
  * [`filter_surfaces_by_error`](#filter_surfaces_by_error)
  * [`plot_w7x_island_types`](#plot_w7x_island_types)
* `plasmasds_fields.w7x.fields`
  * [`add_density`](#add_density)
  * [`filter_surfaces_by_density`](#filter_surfaces_by_density)
  * [`extract_points`](#extract_points)
  * [`make_regular_density_field`](#make_regular_density_field)
* `plasmasds_fields.tools.interpolate`
  * [`ProfileInterpolator1D`](#profileinterpolator1d)
* `plasmasds_fields.tools.plot`
  * [`contour_field`](#contour_field)
  * [`slice_field`](#slice_field)
  * [`animate_field`](#animate_field)
* `plasmasds_fields.models.hesel`
  * [`HESEL`](#hesel)
  * [`expand_hesel`](#expand_hesel)
* `plasmasds_fields.models.motion`
  * [`perturbation_gaussian`](#perturbation_gaussian)
  * [`perturbation_sine`](#perturbation_sine)
  * [`import_density_field`](#import_density_field)
* `plasmasds_fields.models.profilegen`
  * [`create_2d_profile`](#create_2d_profile)

## `plasmasds_fields.w7x.poincare`

W7-X Poincaré flux surfaces: loading, filtering, labelling and plotting of field-line tracer results.

### `Points`

```python
Points(x1, x2, x3, point_type=0)
```

Set of 3-D points stored as coordinate arrays.

The i-th point is `(x1[i], x2[i], x3[i])`. The cylindrical radius `r = sqrt(x1**2 + x2**2)` and the vertical position `z = x3` are derived on construction.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `x1, x2, x3` | array_like | First, second and third coordinate of each point [m], of equal length. |
| `point_type` | int or array_like, default 0 | Type of each point: 0 non-island, 1 island outer side, 2 island inner side. |

### `FluxSurface`

```python
FluxSurface(x1, x2, x3, phi0, point_type=0, density=0)
```

Single magnetic flux surface, sampled as points in a poloidal plane.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `x1, x2, x3` | array_like | Coordinates of the points on the surface [m]. |
| `phi0` | float | Toroidal angle at which the surface was sampled [rad]. |
| `point_type` | int or array_like, default 0 | Type of each point: 0 non-island, 1 island outer side, 2 island inner side. |
| `density` | float, default 0 | Initial density of the surface [m^-3]. |

#### `FluxSurface.update_density`

```python
FluxSurface.update_density(value, ind=None)
```

Set the density of one point-type group or of all groups.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `value` | float | New density [m^-3]. |
| `ind` | int, default None | Index of the point-type group to update. If None, all groups are set to `value`. |

#### `FluxSurface.update_point_type`

```python
FluxSurface.update_point_type(value, mask=None)
```

Set the point type of all points or of the masked points.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `value` | int or array_like | New point type(s). |
| `mask` | array_like of bool, default None | If given, only the points where `mask` is True are updated. |

#### `FluxSurface.filter_points`

```python
FluxSurface.filter_points(mask)
```

Keep only the points where `mask` is True (in place).

**Parameters**

| Name | Type | Description |
|---|---|---|
| `mask` | array_like of bool | Points to keep. |

### `Range`

```python
Range(flt)
```

Extent of the coordinates and densities of a list of flux surfaces.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `flt` | list of FluxSurface | Surfaces to evaluate. |

### `load_w7x_flux_surfaces`

```python
load_w7x_flux_surfaces(filename)
```

Load W7-X flux surfaces from an XML file produced by the field-line tracer.

The XML is expected to contain one entry per flux surface, each with a `phi0` element and a `points` block listing `x1`, `x2` and `x3` coordinate values.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `filename` | str or path-like | Path to the XML file to parse. |

**Returns**

| Type | Description |
|---|---|
| list of FluxSurface | One `FluxSurface` per surface found in the file, in the order they appear. |

### `box_plot_coordinates`

```python
box_plot_coordinates(r_min, z_min, r_max, z_max)
```

Build the polyline coordinates of an axis-aligned rectangle.

The returned arrays describe the four corners of the rectangle in the (R, Z) plane, closed back to the starting point so that `ax.plot(r, z)` draws a complete outline.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `r_min, z_min` | float | Lower-left corner of the box [m]. |
| `r_max, z_max` | float | Upper-right corner of the box [m]. |

**Returns**

| Name | Type | Description |
|---|---|---|
| `r, z` | numpy.ndarray | Five-element arrays of corner coordinates, with the first point repeated at the end to close the rectangle. |

### `plot_w7x_flux_surfaces`

```python
plot_w7x_flux_surfaces(surfaces, magnetic_conf='', r_range=None, z_range=None, phi=nan, boxes=None, aspect=False, save_image=False, legend=False)
```

Plot a Poincaré section of W7-X flux surfaces in the (R, Z) plane.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `surfaces` | list of FluxSurface or field-line-tracer result | Either a list of `FluxSurface` instances (as returned by `load_w7x_flux_surfaces()`) or a field-line-tracer result object exposing `poincare_res.surfs`. |
| `magnetic_conf` | str, default '' | Name of the magnetic configuration, used in the title. |
| `r_range, z_range` | sequence of float, default None | Two-element `[min, max]` axis limits [m]. If None, matplotlib chooses the limits. |
| `phi` | float, default nan | Toroidal angle of the Poincaré section [rad], used in the title. |
| `boxes` | iterable of 4-tuples, default None | Boxes `(r_min, z_min, r_max, z_max)` [m] to overlay on the plot. |
| `aspect` | bool, default False | If True, use an equal aspect ratio. |
| `save_image` | bool or str, default False | If False, the figure is not saved. Otherwise the value is the destination filename and the figure is written as a PNG (`.png` is appended if missing). |
| `legend` | bool, default False | If True, show a legend with one entry per surface. |

**Raises**

| Type | Description |
|---|---|
| TypeError | If `surfaces` is neither a list of FluxSurface instances nor an object exposing `poincare_res.surfs`, or if an element is not a FluxSurface, or if a range has non-numeric elements. |
| ValueError | If `r_range` or `z_range` is not a two-element sequence with start < end. |

### `filter_surfaces_by_range`

```python
filter_surfaces_by_range(flt, surf_range=None, r_range=None, z_range=None)
```

Filter flux surfaces and their points by surface index and (R, Z) range.

The function first selects a contiguous slice of surfaces (`surf_range`), then keeps only the points of each remaining surface whose cylindrical radius `R = sqrt(x1**2 + x2**2)` and vertical position `Z = x3` lie within the ranges. Surfaces left without points are dropped.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `flt` | list of FluxSurface or field-line-tracer result | Either a list of `FluxSurface` instances (as returned by `load_w7x_flux_surfaces()`) or a field-line-tracer result object exposing `poincare_res.surfs`. |
| `surf_range` | sequence of int, default None | Two-element `[start, end]` slice (Python half-open semantics) of the surface list, applied before the point filtering. Bounds are clipped to the valid range. If None, all surfaces are kept. |
| `r_range` | sequence of float, default None | Two-element `[min, max]` interval (inclusive) on R [m]. If None, no constraint on R. |
| `z_range` | sequence of float, default None | Two-element `[min, max]` interval (inclusive) on Z [m]. If None, no constraint on Z. |

**Returns**

| Type | Description |
|---|---|
| list of FluxSurface | Copies of the surfaces that keep at least one point, containing only the points within the ranges. The input surfaces are not modified. |

**Raises**

| Type | Description |
|---|---|
| TypeError | If `flt` is neither a list of FluxSurface instances nor an object exposing `poincare_res.surfs`, or if an element is not a FluxSurface, or if a range has non-numeric (`surf_range`: non-integer) elements. |
| ValueError | If `surf_range`, `r_range` or `z_range` is not a two-element sequence with start < end, or if `surf_range` contains negative indices. |

### `label_surfaces`

```python
label_surfaces(flt, limit_error=0.015, limit_number=100, order=2)
```

Label surface points as non-island or island (outer or inner side).

Each surface is fitted with a polynomial R(Z). A surface counts as an island if the fit error exceeds `limit_error` or if it has more than `limit_number` points. Island points are split into an outer side (point type 1) and an inner side (point type 2), each with its own fit; points at the island tips are assigned to the side whose fit is closer. Points of non-island surfaces get point type 0.

The fit results are stored per point type on each surface: `coeffs` (one coefficient row per type, highest power first, so the last coefficient is R at Z = 0) and `errors` (RMS fit error [m], None for point types without points). The densities are reset to `[0, 0, 0]`. The surfaces are labelled in place.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `flt` | list of FluxSurface or field-line-tracer result | Surfaces to label. |
| `limit_error` | float, default 0.015 | Fit error above which a surface counts as an island [m]. |
| `limit_number` | int, default 100 | Number of points above which a surface counts as an island. |
| `order` | int, default 2 | Order of the polynomial fit. It is reduced automatically for surfaces or sides with too few points. |

**Returns**

| Type | Description |
|---|---|
| list of FluxSurface | The labelled surfaces (the same objects as the input). |

**Raises**

| Type | Description |
|---|---|
| TypeError | If `flt` is neither a list of FluxSurface instances nor an object exposing `poincare_res.surfs`, or if an element is not a FluxSurface, if `limit_error` is not numeric, or if `limit_number` or `order` is not an integer. |
| ValueError | If `limit_error`, `limit_number` or `order` is negative. |

### `filter_surfaces_by_type`

```python
filter_surfaces_by_type(flt, point_types=None)
```

Filter flux surfaces and their points by point type.

Surfaces left without points are dropped.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `flt` | list of FluxSurface or field-line-tracer result | Labelled surfaces (see `label_surfaces()`). |
| `point_types` | sequence of int, default None | Point types to keep: 0 non-island, 1 island outer side, 2 island inner side. If None, all points are kept. |

**Returns**

| Type | Description |
|---|---|
| list of FluxSurface | Copies of the surfaces that contain points of the requested types, with only those points. The input surfaces are not modified. |

**Raises**

| Type | Description |
|---|---|
| TypeError | If `flt` is neither a list of FluxSurface instances nor an object exposing `poincare_res.surfs`, or if an element is not a FluxSurface, or if `point_types` is not a sequence of numbers. |
| ValueError | If `point_types` contains values other than 0, 1 or 2, or if the surfaces have not been labelled with `label_surfaces()`. |

### `filter_surfaces_by_radius`

```python
filter_surfaces_by_radius(surfaces, R_range=None)
```

Filter flux surfaces and their points by the radius of each point type.

The radius of a point-type group is the R of its fit at Z = 0 (see `label_surfaces()`). Surfaces left without points are dropped.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `surfaces` | list of FluxSurface or field-line-tracer result | Labelled surfaces (see `label_surfaces()`). |
| `R_range` | sequence of float, default None | Two-element `[min, max]` interval (exclusive) on the radius of the point-type groups [m]. If None, no constraint on the radius. |

**Returns**

| Type | Description |
|---|---|
| list of FluxSurface | Copies of the surfaces that keep at least one point-type group, with only the points of the groups within `R_range`. The input surfaces are not modified. |

**Raises**

| Type | Description |
|---|---|
| TypeError | If `surfaces` is neither a list of FluxSurface instances nor an object exposing `poincare_res.surfs`, or if an element is not a FluxSurface, or if `R_range` has non-numeric elements. |
| ValueError | If `R_range` is not a two-element sequence with start < end, or if the surfaces have not been labelled with `label_surfaces()`. |

### `filter_surfaces_by_error`

```python
filter_surfaces_by_error(surfaces, error_range=None)
```

Filter flux surfaces and their points by the polynomial fit error.

Surfaces left without points are dropped.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `surfaces` | list of FluxSurface or field-line-tracer result | Labelled surfaces (see `label_surfaces()`). |
| `error_range` | sequence of float, default None | Two-element `[min, max]` interval (exclusive) on the fit error of each point-type group [m]. If None, no constraint on the error. |

**Returns**

| Type | Description |
|---|---|
| list of FluxSurface | Copies of the surfaces that keep at least one point-type group, with only the points of the groups within `error_range`. The input surfaces are not modified. |

**Raises**

| Type | Description |
|---|---|
| TypeError | If `surfaces` is neither a list of FluxSurface instances nor an object exposing `poincare_res.surfs`, or if an element is not a FluxSurface, or if `error_range` has non-numeric elements. |
| ValueError | If `error_range` is not a two-element sequence with start < end, or if the surfaces have not been labelled with `label_surfaces()`. |

### `plot_w7x_island_types`

```python
plot_w7x_island_types(surfaces, labels, magnetic_conf='', r_range=None, z_range=None, phi=nan, boxes=None, aspect=False, save_image=False, legend=False)
```

Plot a Poincaré section in the (R, Z) plane, coloured by point type.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `surfaces` | list of FluxSurface or field-line-tracer result | Labelled surfaces (see `label_surfaces()`). |
| `labels` | list of str | Legend label of each point type, in point-type order (0 non-island, 1 island outer side, 2 island inner side). |
| `magnetic_conf` | str, default '' | Name of the magnetic configuration, used in the title. |
| `r_range, z_range` | sequence of float, default None | Two-element `[min, max]` axis limits [m]. If None, matplotlib chooses the limits. |
| `phi` | float, default nan | Toroidal angle of the Poincaré section [rad], used in the title. |
| `boxes` | iterable of 4-tuples, default None | Boxes `(r_min, z_min, r_max, z_max)` [m] to overlay on the plot. |
| `aspect` | bool, default False | If True, use an equal aspect ratio. |
| `save_image` | bool or str, default False | If False, the figure is not saved. Otherwise the value is the destination filename and the figure is written as a PNG (`.png` is appended if missing). |
| `legend` | bool, default False | If True, show a legend with `labels`. |

**Raises**

| Type | Description |
|---|---|
| TypeError | If `surfaces` is neither a list of FluxSurface instances nor an object exposing `poincare_res.surfs`, or if an element is not a FluxSurface, or if a range has non-numeric elements. |
| ValueError | If `r_range` or `z_range` is not a two-element sequence with start < end, or if the surfaces have not been labelled with `label_surfaces()`. |

## `plasmasds_fields.w7x.fields`

Density allocation on W7-X flux surfaces and conversion of the surface points to scattered and regular 2-D density fields.

### `add_density`

```python
add_density(flt, density_function, keep_unusable=False)
```

Assign densities to the surfaces from a radial profile.

Each point-type group of a surface gets the density of the profile at the group's radius, the R of its polynomial fit at Z = 0 (see `label_surfaces()`). Unlabelled surfaces are labelled first. Point groups without a usable density are then removed, so the result can be passed directly to `extract_points()`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `flt` | list of FluxSurface or field-line-tracer result | Either a list of `FluxSurface` instances or an object exposing `poincare_res.surfs`. |
| `density_function` | callable | Returns the density [m^-3] at a radius R [m], e.g. a `ProfileInterpolator1D` instance (pass the object itself) or a `scipy.interpolate.interp1d` interpolator. Note that `ProfileInterpolator1D` extrapolates linearly outside its position range, so surfaces outside the profile get extrapolated densities. |
| `keep_unusable` | bool, default False | If False, point groups whose density is not positive (zero, negative or NaN) are removed, and surfaces left without points are dropped. If True, all surfaces and points are returned, with only the densities assigned. |

**Returns**

| Type | Description |
|---|---|
| list of FluxSurface | The surfaces with assigned densities. The densities are written onto the input surfaces; surfaces that lose points are copied before trimming, so the input list keeps all its points. |

**Raises**

| Type | Description |
|---|---|
| TypeError | If `flt` is neither a list of FluxSurface instances nor an object exposing `poincare_res.surfs`, or if an element is not a FluxSurface, or if `density_function` is not callable. |

### `filter_surfaces_by_density`

```python
filter_surfaces_by_density(flt, density_range=None)
```

Filter flux surfaces and their points by their assigned density.

Keeps only the points whose point-type group has a density within `density_range`; surfaces left without points are dropped. Points without a usable density are already removed by `add_density()`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `flt` | list of FluxSurface or field-line-tracer result | Surfaces with assigned densities (see `add_density()`). |
| `density_range` | sequence of float, default None | Two-element `[min, max]` interval (inclusive) on the density of each point-type group [m^-3]. If None, all surfaces are kept. |

**Returns**

| Type | Description |
|---|---|
| list of FluxSurface | Copies of the surfaces that keep at least one point, containing only the points within `density_range`. The input surfaces are not modified. |

**Raises**

| Type | Description |
|---|---|
| TypeError | If `flt` is neither a list of FluxSurface instances nor an object exposing `poincare_res.surfs`, or if an element is not a FluxSurface, or if `density_range` has non-numeric elements. |
| ValueError | If `density_range` is not a two-element sequence with start < end, if it contains negative values, or if no density has been assigned (see `add_density()`). |

### `extract_points`

```python
extract_points(surfaces)
```

Flatten the points of all surfaces and their properties into 1-D arrays.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `surfaces` | list of FluxSurface or field-line-tracer result | Surfaces with assigned densities (see `add_density()`), as a list or an object exposing `poincare_res.surfs`. |

**Returns**

| Type | Description |
|---|---|
| dict of numpy.ndarray | Arrays of shape `(N,)`, one entry per point of all surfaces:<br><br>• `"x1"`, `"x2"`, `"x3"`: point coordinates [m].<br>• `"r"`: cylindrical radius [m].<br>• `"z"`: vertical position [m].<br>• `"density"`: density of the point's point-type group [m^-3].<br>• `"point_type"`: point type (0 non-island, 1 island outer side, 2 island inner side).<br>• `"surface_radius"`: radius of the point's point-type group, the R of its fit at Z = 0 [m]. |

**Raises**

| Type | Description |
|---|---|
| TypeError | If `surfaces` is neither a list of FluxSurface instances nor an object exposing `poincare_res.surfs`, or if an element is not a FluxSurface. |
| ValueError | If no density has been assigned (see `add_density()`). |

### `make_regular_density_field`

```python
make_regular_density_field(r, z, density, dr=0.0005, dz=0.0005, bottom_value=1e+16, r_limits=None, z_limits=None, method='linear', fill_with_nearest=True)
```

Interpolate scattered `(r, z, density)` data onto a regular grid.

Builds R and Z axes spanning the data (or `r_limits` / `z_limits`) with spacings `dr` and `dz`, and evaluates the density on the grid with `griddata()`. Grid points outside the convex hull of the data are optionally filled by nearest-neighbour interpolation. Finally the field is clamped from below by `bottom_value`, which also replaces any remaining NaNs.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `r, z, density` | array_like, shape (N,) | Scattered data: cylindrical radius [m], vertical position [m] and density [m^-3] of each point, e.g. from `extract_points()`. |
| `dr, dz` | float, default 0.0005 | Grid spacing along R and Z [m]. |
| `bottom_value` | float, default 1e16 | Floor density [m^-3]. No grid value is below it, and NaNs are replaced with it. |
| `r_limits, z_limits` | sequence of float, default None | Two-element `[min, max]` grid bounds [m]. If None, the data extent is used for that axis. |
| `method` | str, default "linear" | Interpolation method passed to `griddata()` (`"linear"`, `"cubic"` or `"nearest"`). |
| `fill_with_nearest` | bool, default True | If True, grid points left NaN by the interpolation (typically outside the convex hull of the data) are filled by a nearest-neighbour pass before the floor is applied. |

**Returns**

| Name | Type | Description |
|---|---|---|
| `R_axis` | numpy.ndarray, shape (NR,) | R coordinates of the grid [m]. |
| `Z_axis` | numpy.ndarray, shape (NZ,) | Z coordinates of the grid [m]. |
| `density_grid` | numpy.ndarray, shape (NZ, NR) | Density on the grid [m^-3], with `density_grid[i, j]` at `(R_axis[j], Z_axis[i])` (the layout used by `matplotlib.pyplot.contourf`). |

**Raises**

| Type | Description |
|---|---|
| TypeError | If `r` or `z` is not a sequence of numbers, if `dr`, `dz` or `bottom_value` is not numeric, or if a limit has non-numeric elements. |
| ValueError | If `dr` or `dz` is not positive, if `bottom_value` is negative, or if `r_limits` or `z_limits` is not a two-element sequence with start < end. |

## `plasmasds_fields.tools.interpolate`

1-D profile interpolator with editable datapoints.

### `ProfileInterpolator1D`

```python
ProfileInterpolator1D(position, profile)
```

Linear 1-D interpolator of a profile, with editable datapoints.

The profile is interpolated linearly between the datapoints and extrapolated linearly outside them. Datapoints can be corrected (`correct_datapoints()`) or added (`add_datapoints()`), and `reset()` restores the original data. Calling the instance interpolates the profile, so it can be passed directly as `density_function` to `add_density()`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `position` | array_like | Positions of the datapoints, e.g. R coordinates [m]. They do not need to be sorted. |
| `profile` | array_like | Profile values at `position`, e.g. densities [m^-3]. |

#### `ProfileInterpolator1D.correct_datapoints`

```python
ProfileInterpolator1D.correct_datapoints(position_value, profile_value, by_index=False)
```

Overwrite the profile at one or more existing datapoints.

By default `position_value` is a position, and the closest datapoint in `self.position` is corrected. With `by_index=True`, `position_value` is an index (or indices) into `self.position` / `self.profile`. Corrections are cumulative: each call builds on the current datapoints, including earlier corrections.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `position_value` | float, int or array_like | Position(s) of the datapoint(s) to overwrite, or their index/indices if `by_index` is True. |
| `profile_value` | float or array_like | New profile value(s). Either a scalar or the same shape as `position_value`. |
| `by_index` | bool, default False | If True, treat `position_value` as index/indices rather than positions. Indices follow the order of the arrays given at construction, with datapoints from `add_datapoints()` appended at the end. |

**Raises**

| Type | Description |
|---|---|
| ValueError | If `profile_value` is neither a scalar nor the same shape as `position_value`. |

#### `ProfileInterpolator1D.add_datapoints`

```python
ProfileInterpolator1D.add_datapoints(position_value, profile_value)
```

Append new datapoints and rebuild the interpolator.

New datapoints are appended at the end, so existing indices are unchanged. Only the current datapoints are extended: `reset()` discards added datapoints along with corrections.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `position_value` | float, int or array_like | Position(s) of the new datapoint(s). |
| `profile_value` | float or array_like | Profile value(s) of the new datapoint(s). Either a scalar or the same shape as `position_value`. |

**Raises**

| Type | Description |
|---|---|
| ValueError | If `profile_value` is neither a scalar nor the same shape as `position_value`. |

#### `ProfileInterpolator1D.reset`

```python
ProfileInterpolator1D.reset()
```

Restore the original datapoints and rebuild the interpolator.

Discards all corrections and added datapoints.

#### `ProfileInterpolator1D.show`

```python
ProfileInterpolator1D.show(show_original=True, ax=None)
```

Plot the current profile, optionally with the original datapoints.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `show_original` | bool, default True | If True, overlay the original datapoints as a scatter plot. |
| `ax` | matplotlib.axes.Axes, default None | Axes to draw on. If None, a new figure is created and `plt.show()` is called before returning. |

**Returns**

| Type | Description |
|---|---|
| matplotlib.axes.Axes | The axes that were drawn on. |

## `plasmasds_fields.tools.plot`

Plotting of 2-D and time-dependent (R, Z) fields: contour plots, slices and GIF animations.

### `contour_field`

```python
contour_field(R, Z, field, r_range=None, z_range=None, levels=None, filled=True, log=False, cmap=None, ax=None, colorbar=True, cbar_label='Density [m^-3]', equal_aspect=True, title='W7X 2D density plot', contour_lines=False, save_image=None)
```

Contour-plot a scalar field on the (R, Z) plane.

Accepts either a regular grid (as produced by `make_regular_density_field()`) or scattered data (as produced by `extract_points()`); the layout is detected from `field.ndim`:

* **Regular**: `R` and `Z` are 1-D axes of length NR and NZ, and `field` is 2-D with shape (NZ, NR) or (NR, NZ). The layout is detected by matching `field.shape` against the axis lengths and transposed if needed, so R is always on the x-axis; a square field is taken as (NZ, NR). Plotted with `contourf()` / `contour()`.
* **Scattered**: `R`, `Z` and `field` are 1-D arrays of equal length N. Plotted with `tricontourf()` / `tricontour()`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `R, Z, field` | array_like | Coordinates [m] and field values, in the regular or scattered layout described above. |
| `r_range, z_range` | sequence of float, default None | Two-element `[min, max]` window on R and Z [m]. The field is restricted to it before plotting (regular grids are sliced, scattered points are masked). |
| `levels` | int or array_like, default None | Number of contour levels or explicit level values, forwarded to matplotlib. If `log` is True and `levels` is None, 30 log-spaced levels are generated from the positive field values. |
| `filled` | bool, default True | If True, draw filled contours (`contourf` / `tricontourf`), otherwise line contours (`contour` / `tricontour`). |
| `log` | bool, default False | If True, use a logarithmic colour normalization (`LogNorm`). |
| `cmap` | str or Colormap, default None | Colormap forwarded to matplotlib. |
| `ax` | matplotlib.axes.Axes, default None | Axes to draw on. If None, a new figure is created and `plt.show()` is called before returning. |
| `colorbar` | bool, default True | If True, attach a colorbar to `ax`. |
| `cbar_label` | str, default "Density [m^-3]" | Label of the colorbar. None or `""` omits it. |
| `equal_aspect` | bool, default True | If True, use the same scale for R and Z (`ax.set_aspect("equal")`). |
| `title` | str, default "W7X 2D density plot" | Axes title, drawn in bold. None or `""` omits it. |
| `contour_lines` | bool, default False | If True, overlay thin black contour lines at the same levels. |
| `save_image` | str or path-like, default None | If given, the figure is saved to this path before it is shown; the format follows the file extension. |

**Returns**

| Type | Description |
|---|---|
| matplotlib.contour.QuadContourSet or matplotlib.tri.TriContourSet | The contour set produced by matplotlib; `cs.axes` gives the axes. |

**Raises**

| Type | Description |
|---|---|
| ValueError | If, for a regular grid, `R` or `Z` is not 1-D or `field` does not match their lengths, or if, for scattered data, `R`, `Z` and `field` do not have the same shape. |

### `slice_field`

```python
slice_field(R, Z, t, field, field_name, at_t=None, at_r=None, at_z=None, r_range=None, z_range=None, t_range=None, cbar_label='', levels=30, cmap=None, log=False, axis_order=None, equal_aspect=None, contour_lines=False, ax=None, save_image=None, time_resolution='s', figsize=None, dpi=100, plot_3d=False)
```

Plot a 2-D slice of a 3-D (R, Z, t) field.

Exactly one of `at_t`, `at_r`, `at_z` must be given; it selects the axis to slice and the coordinate of the slice (the nearest sample is used). The 2-D slice is plotted on the remaining axes:

* `at_t`: the (R, Z) plane (snapshot).
* `at_r`: the (t, Z) plane (time evolution at fixed R).
* `at_z`: the (t, R) plane (time evolution at fixed Z).

The axis layout of `field` is detected as in `animate_field()`, e.g. (t, Z, R) from `extract_field()` or (t, R, Z) from `plasmasds_fields.models.motion`. Pass `axis_order` when the axis lengths are ambiguous.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `R, Z, t` | array_like | 1-D coordinate axes: R [m], Z [m], t [s]. |
| `field` | array_like | 3-D scalar field; some permutation of (R, Z, t). |
| `field_name` | str | Name of the field, shown in the title together with the slice coordinate. |
| `at_t, at_r, at_z` | float, default None | Coordinate of the slice; exactly one must be given. `at_t` is in the unit selected by `time_resolution`, `at_r` and `at_z` are in [m]. |
| `r_range, z_range, t_range` | sequence of float, default None | Two-element `[min, max]` crops applied before slicing. `r_range` and `z_range` are in [m], `t_range` in the unit selected by `time_resolution`. |
| `cbar_label` | str, default "" | Label of the colorbar (e.g. `"n [m^-3]"` or `"T_e [eV]"`). |
| `levels` | int or array_like, default 30 | Number of contour levels or explicit level values. An int gives levels spaced linearly (logarithmically if `log` is True) between the minimum and maximum of the slice. |
| `cmap` | str or Colormap, default None | Colormap forwarded to matplotlib. |
| `log` | bool, default False | If True, use a logarithmic colour normalization (`LogNorm`). |
| `axis_order` | sequence of {"R", "Z", "t"}, default None | Labels of the three axes of `field`. If None, they are detected from the axis lengths. |
| `equal_aspect` | bool, default None | If True, use the same scale on both axes. If None, True for slices at fixed t (R and Z share units) and False otherwise. |
| `contour_lines` | bool, default False | If True, overlay thin black contour lines at the same levels. |
| `ax` | matplotlib.axes.Axes, default None | Axes to draw on. If None, a new figure is created and `show()` is called before returning. |
| `save_image` | str or path-like, default None | If given, the figure is saved to this path before it is shown. |
| `time_resolution` | {"s", "ms", "us"}, default "s" | Unit of the time coordinate in `at_t`, `t_range`, the time axis and the title. |
| `figsize` | tuple of float, default None | Forwarded to `subplots()`. |
| `dpi` | int, default 100 | Figure resolution. |
| `plot_3d` | bool, default False | If True, render the slice as a 3-D surface with the field values on the vertical axis instead of a filled contour. `equal_aspect` is ignored, and `contour_lines` overlays 3-D contour lines. |

**Returns**

| Type | Description |
|---|---|
| matplotlib.artist.Artist | The plotted artist: a `QuadContourSet`, or a `Poly3DCollection` for `plot_3d=True`. |

**Raises**

| Type | Description |
|---|---|
| ValueError | If not exactly one of `at_t`, `at_r`, `at_z` is given, if `time_resolution` is invalid, if `R`, `Z`, `t` are not 1-D or `field` is not 3-D, if the axis layout is ambiguous or `axis_order` is invalid, if `log` is True and the slice has no positive values, or if `plot_3d` is True and `ax` is not a 3-D axes. |

### `animate_field`

```python
animate_field(R, Z, t, field, field_name, cbar_label, save_path, r_range=None, z_range=None, t_range=None, fps=10, cmap=None, log=False, levels=30, axis_order=None, equal_aspect=True, figsize=None, dpi=100, time_resolution='s')
```

Animate the time evolution of one to four (R, Z) fields as a GIF.

Renders one filled-contour frame per time step for each field and writes the animation to `save_path` with `PillowWriter`. The fields are shown side by side (1 field: 1 x 1, 2: 1 x 2, 3: 1 x 3, 4: 2 x 2), each with its own colour scale and colorbar; the time stamp is drawn once as the figure title. The colour scale of each field is computed once from its minimum and maximum over the cropped volume, so it stays fixed across frames.

For a single field, pass `field` as a 3-D array and `cbar_label` as a string; for several fields, pass both as lists of matching length. All fields must have the same shape and share the axes `R`, `Z`, `t`.

The axis layout is detected by matching the lengths of `R`, `Z` and `t` against the field shape, so both layouts used in this project work:

* HESEL (`extract_field()`): (t, Z, R); pass `hesel.R_axis`, `hesel.Z_axis`, `hesel.time_axis`.
* Motion (`perturbation_gaussian()`, `perturbation_sine()`, `import_density_field()`): (t, R, Z); pass `data["R"]`, `data["Z"]`, `data["t"]`, `data["field"]`.

Pass `axis_order` when the axis lengths are ambiguous (e.g. NR == NZ).

**Parameters**

| Name | Type | Description |
|---|---|---|
| `R, Z, t` | array_like | 1-D coordinate axes shared by all fields: R [m], Z [m], t [s]. |
| `field` | array_like or sequence of array_like | A 3-D field, or a list of up to four 3-D fields of identical shape; each a permutation of (R, Z, t). |
| `field_name` | str | Title of the animation, drawn once above all subplots. |
| `cbar_label` | str or sequence of str | Colorbar label of each field (e.g. `"n [m^-3]"`); one per field. |
| `save_path` | str or path-like | Output path of the GIF; `.gif` is appended if missing. |
| `r_range, z_range, t_range` | sequence of float, default None | Two-element `[min, max]` crops applied to all fields. `r_range` and `z_range` are in [m], `t_range` in the unit selected by `time_resolution`. |
| `fps` | int, default 10 | Frames per second of the GIF. |
| `cmap` | str or Colormap, default None | Colormap forwarded to matplotlib, shared by all subplots. |
| `log` | bool, default False | If True, use a logarithmic colour normalization (`LogNorm`) for every field; non-positive values are clipped to the field's smallest positive value. |
| `levels` | int or array_like, default 30 | Number of contour levels or explicit level values. An int gives levels spaced linearly (logarithmically if `log` is True) between each field's minimum and maximum. |
| `axis_order` | sequence of {"R", "Z", "t"}, default None | Labels of the three axes of the fields, e.g. `("t", "Z", "R")` for HESEL or `("t", "R", "Z")` for motion. If None, they are detected from the axis lengths. |
| `equal_aspect` | bool, default True | If True, use the same scale for R and Z on every subplot. |
| `figsize` | tuple of float, default None | Forwarded to `subplots()`. If None, `(6 * ncols, 4.5 * nrows)` for the subplot layout. |
| `dpi` | int, default 100 | Resolution of the GIF. |
| `time_resolution` | {"s", "ms", "us"}, default "s" | Unit of `t_range` and of the time stamp in the title (two decimal places). |

**Returns**

| Type | Description |
|---|---|
| matplotlib.animation.FuncAnimation | The animation, already saved to `save_path`. |

**Raises**

| Type | Description |
|---|---|
| ValueError | If `time_resolution` is invalid, if there are not 1-4 fields or the number of `cbar_label` entries differs, if `R`, `Z`, `t` are not 1-D or a field is not 3-D or differs in shape, if the axis layout is ambiguous or `axis_order` is invalid, if fewer than two R or Z samples or no time step remain after cropping, or if `log` is True and a field has no positive values. |

## `plasmasds_fields.models.hesel`

Reading and extending HESEL simulation output.

### `HESEL`

```python
HESEL(path)
```

Data handler for HESEL simulation output stored in large HDF5 files.

On construction the R, Z and time axes are loaded from the `data/xanimation` group and their grid spacings are derived. The HDF5 file stays open as `self.file`, so field datasets can be read lazily, section by section, with `extract_field()`.

The handler can be used as a context manager:

```python
with HESEL("run.h5") as hesel:
    ...
```

or closed explicitly with `close()`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `path` | str or path-like | Path to the HESEL HDF5 output file. |

#### `HESEL.extract_field`

```python
HESEL.extract_field(field, r_range=None, z_range=None, t_range=None)
```

Read a section of a HESEL field from `data/xanimation/<field>`.

The dataset is 3-D with shape (time, Z, R). Only the requested section is read from disk.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `field` | {"density", "electron_temperature", "ion_temperature"} | Name of the dataset to read. |
| `r_range, z_range, t_range` | float or sequence of float, default None | Selection along R [m], Z [m] and time [s]:<br><br>• None: keep the whole axis.<br>• Scalar: keep only the nearest sample; the axis is dropped from the result.<br>• Two-element `[min, max]`: keep the contiguous block of samples between the samples nearest to the endpoints. |

**Returns**

| Type | Description |
|---|---|
| numpy.ndarray | The selected section, with axes in the order (time, Z, R), minus the axes selected by a scalar. |

**Raises**

| Type | Description |
|---|---|
| ValueError | If `field` is not a valid dataset name, or if a range has more than two elements. |

#### `HESEL.close`

```python
HESEL.close()
```

Close the HDF5 file. Safe to call more than once.

### `expand_hesel`

```python
expand_hesel(field, R_axis, Z_axis, n_z=1, n_sol=0, n_edge=0, r_axis=-1, z_axis=-2)
```

Expand a HESEL field along R and/or Z.

Three independent expansions can be combined in one call:

* **Edge** (`n_edge > 0`): prepend `n_edge` R samples below `R_axis[0]`, filled per frame with the Z-average of the innermost R column of `field`.
* **SOL** (`n_sol > 0`): append `n_sol` R samples above `R_axis[-1]`, filled per frame with the Z-average of the outermost R column.
* **Periodic Z stacking** (`n_z > 1`): concatenate `n_z` copies of the field along Z, assuming periodic boundary conditions in Z.

The extended axes keep the original grid spacings. With the defaults `n_z=1, n_sol=0, n_edge=0` the inputs are returned unchanged (as arrays).

**Parameters**

| Name | Type | Description |
|---|---|---|
| `field` | array_like | Field to expand, e.g. (time, Z, R) from `extract_field()` or a 2-D (Z, R) snapshot. |
| `R_axis, Z_axis` | array_like | 1-D, uniformly spaced R and Z axes [m] matching the `r_axis` and `z_axis` dimensions of `field`. |
| `n_z` | int, default 1 | Number of periodic copies along Z; 1 leaves Z unchanged. |
| `n_sol` | int, default 0 | Number of SOL samples appended on the high-R side. |
| `n_edge` | int, default 0 | Number of edge samples prepended on the low-R side. |
| `r_axis` | int, default -1 | Axis of `field` corresponding to R. |
| `z_axis` | int, default -2 | Axis of `field` corresponding to Z. |

**Returns**

| Name | Type | Description |
|---|---|---|
| `field_expanded` | numpy.ndarray | The expanded field, with the R axis longer by `n_edge + n_sol` and the Z axis `n_z` times longer. |
| `R_expanded` | numpy.ndarray | Extended R axis (ascending), length `R_axis.size + n_edge + n_sol` [m]. |
| `Z_expanded` | numpy.ndarray | Extended Z axis, length `n_z * Z_axis.size` [m]. |

**Raises**

| Type | Description |
|---|---|
| ValueError | If `n_z`, `n_sol` or `n_edge` is not an integer, if `n_z` < 1, or if `n_sol` or `n_edge` is negative. |

## `plasmasds_fields.models.motion`

Time-dependent density perturbations on 2-D background fields: Gaussian filaments and sine waves, with HDF5 input and output.

### `perturbation_gaussian`

```python
perturbation_gaussian(R, Z, field, dt, r_trajectory, z_trajectory, perturbation_fwhm, perturbation_ampl, file=None, return_array=True)
```

Simulate travelling Gaussian filaments on a 2-D background density field.

At each time step, every filament is added to the background field as a round 2-D Gaussian, evaluated within ±3 sigma of its centre. The result can be written to an HDF5 file and/or returned in memory.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `R` | numpy.ndarray, shape (NR,) | R coordinates of the grid [m]. |
| `Z` | numpy.ndarray, shape (NZ,) | Z coordinates of the grid [m]. |
| `field` | numpy.ndarray, shape (NR, NZ) or (NZ, NR) | Background density field [m^-3]. The (NZ, NR) layout of `make_regular_density_field()` is transposed automatically; a square field is taken as (NR, NZ). |
| `dt` | float | Time step [s]. |
| `r_trajectory` | list of array_like, length n_filaments | R position of each filament at each time step [m]: `r_trajectory[f_i][t_i]` is the R of filament `f_i` at step `t_i`. None or NaN values mean the filament is absent. |
| `z_trajectory` | list of array_like, length n_filaments | Z position of each filament at each time step [m], indexed like `r_trajectory`. None or NaN values mean the filament is absent.<br><br>Trajectories (and per-step `perturbation_fwhm` / `perturbation_ampl` lists) may have different lengths: the number of frames is set by the longest trajectory, and a filament is absent in the frames beyond the end of its own data. |
| `perturbation_fwhm` | float or list of array_like, length n_filaments | Full width at half maximum of the filaments [m]. A scalar applies to all filaments and time steps; a list is indexed like `r_trajectory`. The Gaussian sigma is FWHM / (2 sqrt(2 ln 2)) ≈ FWHM / 2.3548. |
| `perturbation_ampl` | float or list of array_like, length n_filaments | Peak amplitude of the filaments [m^-3]. A scalar applies to all filaments and time steps; a list is indexed like `r_trajectory`. |
| `file` | str or path-like, default None | If given, the result is written to an HDF5 file at this path, with datasets `"R"`, `"Z"`, `"t"` and one dataset per time step named `"field_TTTTT"` (zero-padded frame number). The file is closed even if an error occurs. |
| `return_array` | bool, default True | If True, the time-resolved field is kept in memory and returned. Set to False to save memory when only the file output is needed. |

**Returns**

| Type | Description |
|---|---|
| dict or None | If `return_array` is True, a dictionary with:<br><br>• `"R"`: R coordinates, shape (NR,) [m].<br>• `"Z"`: Z coordinates, shape (NZ,) [m].<br>• `"t"`: time axis, shape (Nt,) [s].<br>• `"field"`: density field at each time step, shape (Nt, NR, NZ) [m^-3].<br><br>None if `return_array` is False. |

**Raises**

| Type | Description |
|---|---|
| ValueError | If `field` does not match the lengths of `R` and `Z`, or if `z_trajectory`, `perturbation_fwhm` or `perturbation_ampl` (when given per filament) has a different number of filaments than `r_trajectory`. |

### `perturbation_sine`

```python
perturbation_sine(R, Z, field, dt, nt, r_trajectory, perturbation_speed, perturbation_wavelength, perturbation_ampl, file=None, return_array=True)
```

Simulate a travelling sine perturbation of a 2-D background density field.

The perturbation is a sine wave around a vertical centre line, `r_trajectory`, travelling along Z. At each time step and Z grid point, all densities between the centre line and the displaced wave are set to the background density at the centre line, i.e. the density profile is flattened over the displacement. The result can be written to an HDF5 file and/or returned in memory.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `R` | numpy.ndarray, shape (NR,) | R coordinates of the grid [m]. |
| `Z` | numpy.ndarray, shape (NZ,) | Z coordinates of the grid [m]. |
| `field` | numpy.ndarray, shape (NR, NZ) or (NZ, NR) | Background density field [m^-3]. The (NZ, NR) layout of `make_regular_density_field()` is transposed automatically; a square field is taken as (NR, NZ). |
| `dt` | float | Time step [s]. |
| `nt` | int | Number of time steps (total time nt * dt). |
| `r_trajectory` | float or numpy.ndarray, shape (NZ,) | R position of the centre line of the wave at each Z grid point [m], usually a parabolic line along Z. A scalar gives a straight vertical centre line. |
| `perturbation_speed` | float | Propagation speed of the wave along Z [m/s]; positive values travel towards larger Z. |
| `perturbation_wavelength` | float | Wavelength of the wave along Z [m]. |
| `perturbation_ampl` | float | Amplitude of the radial displacement of the wave [m]. |
| `file` | str or path-like, default None | If given, the result is written to an HDF5 file at this path, with datasets `"R"`, `"Z"`, `"t"` and one dataset per time step named `"field_TTTTT"` (zero-padded frame number). The file is closed even if an error occurs. |
| `return_array` | bool, default True | If True, the time-resolved field is kept in memory and returned. Set to False to save memory when only the file output is needed. |

**Returns**

| Type | Description |
|---|---|
| dict or None | If `return_array` is True, a dictionary with:<br><br>• `"R"`: R coordinates, shape (NR,) [m].<br>• `"Z"`: Z coordinates, shape (NZ,) [m].<br>• `"t"`: time axis, shape (Nt,) [s].<br>• `"field"`: density field at each time step, shape (Nt, NR, NZ) [m^-3].<br><br>None if `return_array` is False. |

**Raises**

| Type | Description |
|---|---|
| ValueError | If `field` does not match the lengths of `R` and `Z`, or if `r_trajectory` is neither a scalar nor one value per Z grid point. |

### `import_density_field`

```python
import_density_field(file)
```

Read a density field simulation from an HDF5 file.

Reads files written by `perturbation_gaussian()` or `perturbation_sine()`, with datasets `"R"`, `"Z"`, `"t"` and one 2-D snapshot per time step named `"field_TTTTT"` (zero-padded frame number).

**Parameters**

| Name | Type | Description |
|---|---|---|
| `file` | str or path-like | Path to the HDF5 file. |

**Returns**

| Type | Description |
|---|---|
| dict | Dictionary with:<br><br>• `"R"`: R coordinates, shape (NR,) [m].<br>• `"Z"`: Z coordinates, shape (NZ,) [m].<br>• `"t"`: time axis, shape (Nt,) [s].<br>• `"field"`: density field at each time step, shape (Nt, NR, NZ) [m^-3], in order of the frame number in the dataset names. |

**Raises**

| Type | Description |
|---|---|
| KeyError | If the file has no `"R"`, `"Z"` or `"t"` dataset. |

## `plasmasds_fields.models.profilegen`

Generic 2-D background density profiles.

### `create_2d_profile`

```python
create_2d_profile(R0=0, R1=0.2, Z0=0, Z1=0.3, dR=0.0005, dZ=0.0005, edge_value=2e+19, SOL_value=2e+18, g=20, R_LCFS=0.1)
```

Create a 2-D density profile with a tanh transition across the LCFS.

The density is uniform in Z and follows a tanh ramp in R, centred at the last closed flux surface `R_LCFS`:

```python
SOL_value + (edge_value - SOL_value) / 2
    * (1 + tanh(g * (R - R_LCFS)))
```

For g > 0 it approaches `SOL_value` well below `R_LCFS` (small R) and `edge_value` well above it (large R).

**Parameters**

| Name | Type | Description |
|---|---|---|
| `R0` | float, default 0 | Start of the domain in R [m]. |
| `R1` | float, default 0.2 | End of the domain in R [m], not included (as in `numpy.arange`). |
| `Z0` | float, default 0 | Start of the domain in Z [m]. |
| `Z1` | float, default 0.3 | End of the domain in Z [m], not included. |
| `dR` | float, default 0.0005 | Grid spacing in R [m]. |
| `dZ` | float, default 0.0005 | Grid spacing in Z [m]. |
| `edge_value` | float, default 2e19 | Density on the large-R side of the transition [m^-3]. |
| `SOL_value` | float, default 0.2e19 | Density on the small-R side of the transition [m^-3]. |
| `g` | float, default 20 | Steepness of the tanh transition [1/m]; higher values give a steeper ramp. |
| `R_LCFS` | float, default 0.1 | Position of the last closed flux surface in R [m], where the transition is centred. |

**Returns**

| Name | Type | Description |
|---|---|---|
| `R` | numpy.ndarray, shape (NR,) | R coordinates from `R0` up to (excluding) `R1`, spacing `dR` [m]. |
| `Z` | numpy.ndarray, shape (NZ,) | Z coordinates from `Z0` up to (excluding) `Z1`, spacing `dZ` [m]. |
| `field` | numpy.ndarray, shape (NR, NZ) | Density [m^-3], following the tanh profile along R and uniform along Z. |
