plasmasds_fields needs Python 3.11 or newer and runs on Linux and Windows.

## From PyPI

```bash
pip install plasmasds_fields
```

pip also installs the dependencies: numpy, scipy, matplotlib, h5py, Pillow and `plasmasds_utility`. Released versions and their changes are listed on [PyPI](https://pypi.org/project/plasmasds_fields/) and in the [changelog](https://github.com/plasma-sds/plasmasds_fields/blob/master/CHANGELOG.md).

To upgrade to the latest release:

```bash
pip install --upgrade plasmasds_fields
```

## Development version

The latest state of the `development` branch, from GitHub (this needs `git`):

```bash
pip install "plasmasds_fields @ git+https://github.com/plasma-sds/plasmasds_fields@development"
```

## Editable install

To work on the code, clone the repository and install it in editable mode, so changes to the code take effect without reinstalling:

```bash
git clone https://github.com/plasma-sds/plasmasds_fields
cd plasmasds_fields
pip install -e .
```

Then run the tests from the repository root:

```bash
python -m unittest -v
```

The development workflow and the release process are described in the [README](https://github.com/plasma-sds/plasmasds_fields#development).

## Checking the installation

```python
import plasmasds_fields
print(plasmasds_fields.__version__)
```

## Example data

The package has two public example datasets on the plasma-sds data server: a W7-X Poincaré section from the field-line tracer and a radial density profile. `plasmasds_utility` downloads them on first use and caches them locally:

```python
from plasmasds_utility import DataClient

data = DataClient("plasmasds_fields")
poincare_file = data.get("test_dataset/test_poincare.xml", private=False)
profile_file = data.get("test_dataset/test_profile.txt", private=False)
```

`get` returns the local path of the cached file. The same datasets are used by the [[Usage examples]] and by the unit tests; without network access, the tests that need them are skipped.

## Upgrading from the pre-package code

Before 0.1.0 the modules were imported from the repository folders, with the repository root on the Python path (e.g. `from w7x import poincare`). They are now part of the `plasmasds_fields` package: install it as above, and prefix the imports in scripts and notebooks with `plasmasds_fields.`:

| Before | Now |
|---|---|
| `from w7x import poincare, fields` | `from plasmasds_fields.w7x import poincare, fields` |
| `from tools.interpolate import ProfileInterpolator1D` | `from plasmasds_fields.tools.interpolate import ProfileInterpolator1D` |
| `from tools import plot` | `from plasmasds_fields.tools import plot` |
| `from models import hesel, motion, profilegen` | `from plasmasds_fields.models import hesel, motion, profilegen` |
