# sqlparse : 0.3.0

This patch is based on sqlparse version 0.3.0, which is available at:
unknown

## Affected CVEs:
- CVE-2023-30608
- CVE-2024-4340
- CVE-2026-59894
- CVE-2026-71491
- CVE-2026-54284
- GHSA-27jp-wm6q-gp25
- GHSA-62qf-jcq8-8gxw
- AIKIDO-2026-576438
- CVE-2026-112307
- GHSA-457h-p88w-wq8p

## How to Apply:
1. Clone or download the source code for sqlparse
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `python -m build` or `pip install -e .`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
