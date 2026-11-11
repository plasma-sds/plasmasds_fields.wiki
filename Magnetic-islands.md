W7-X edge configurations have magnetic islands: chains of closed flux surfaces around the island O-points. In a Poincaré section an island surface is a closed loop, so a single R(Z) curve cannot describe it, and the density of the profile differs between its outer and inner side. `plasmasds_fields.w7x.poincare.label_surfaces` recognises these surfaces and splits them, so that `plasmasds_fields.w7x.fields.add_density` can give each side its own density.

## Point types

`label_surfaces` gives every point of a surface a point type:

| Point type | Meaning |
|---|---|
| 0 | non-island surface |
| 1 | island surface, outer side (larger R) |
| 2 | island surface, inner side (smaller R) |

## How the labelling works

1. Each surface is fitted with a polynomial R(Z) (`order`, default 2).
2. A surface counts as an island surface if the RMS fit error exceeds `limit_error` (default 0.015 m), or if it has more than `limit_number` points (default 100). A regular surface follows an R(Z) curve closely; an island loop does not.
3. The points of an island surface are split into an outer and an inner side, and each side gets its own fit.
4. Near the island tips the two sides meet, and a point could belong to either. Each tip point is assigned to the side whose fit is closer.
5. The results are stored on each surface, per point type:
   * `coeffs`: one row of fit coefficients per point type, highest power first. The last coefficient is R at Z = 0, the radius of that side.
   * `errors`: the RMS fit error [m] per point type, None for types without points.

   The densities are reset to `[0, 0, 0]`.

The surfaces are labelled in place; `label_surfaces` also returns them.

## Densities on island surfaces

`add_density` evaluates the density profile at the radius of each point-type group (the R at Z = 0 of its fit). The outer and inner side of an island therefore get different densities, matching their positions in the profile, and the regular density field built from them resolves the island.

## Validated window

The labelling is validated for points with **R ≥ 6.1 m and |Z| ≤ 1 m**, the outboard edge region of W7-X. For points outside this window, `label_surfaces` warns that the labelling and the densities may be inaccurate. Restrict the surfaces to the region of interest first:

```python
from plasmasds_fields.w7x.poincare import filter_surfaces_by_range, label_surfaces

surfaces = filter_surfaces_by_range(surfaces, r_range=[6.1, 6.3], z_range=[-0.5, 0.5])
surfaces = label_surfaces(surfaces)
```

## Checking the labels

Plot the section coloured by point type, or keep only some types:

```python
from plasmasds_fields.w7x.poincare import filter_surfaces_by_type, plot_w7x_island_types

plot_w7x_island_types(surfaces, ["non-island", "island outer", "island inner"],
                      r_range=[6.1, 6.3], z_range=[-0.5, 0.5], legend=True)

islands = filter_surfaces_by_type(surfaces, point_types=[1, 2])
```

If regular surfaces are labelled as islands, or the other way round, adjust `limit_error` and `limit_number`. The full workflow is in [[Usage examples]].
