# zarr : 3.2.1

This patch is based on zarr version 3.2.1, which is available at:
unknown

## Affected CVEs:
- GHSA-2q52-vcx8-m9c8
- GHSA-4mr2-qjmr-phgp
- GHSA-6vgp-j5w5-j5cw
- GHSA-8fw9-fwqh-wx3g

## How to Apply:
1. Clone or download the source code for zarr
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `python -m build` or `pip install -e .`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
