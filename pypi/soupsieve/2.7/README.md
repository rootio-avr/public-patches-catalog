# soupsieve : 2.7

This patch is based on soupsieve version 2.7, which is available at:
unknown

## Affected CVEs:
- CVE-2026-49476
- CVE-2026-49477
- AIKIDO-2026-11057
- AIKIDO-2026-18287
- CVE-2026-126191
- CVE-2026-126190
- AIKIDO-2026-552858
- AIKIDO-2026-590551
- GHSA-gcq2-p324-qj2v
- GHSA-98qm-p6jx-5wj2

## How to Apply:
1. Clone or download the source code for soupsieve
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `python -m build` or `pip install -e .`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
