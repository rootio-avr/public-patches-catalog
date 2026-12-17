# msgpack : 1.1.2

This patch is based on msgpack version 1.1.2, which is available at:
unknown

## Affected CVEs:
- GHSA-6v7p-g79w-8964
- CVE-2026-114613
- GHSA-j8c6-9vc5-hj6x

## How to Apply:
1. Clone or download the source code for msgpack
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `python -m build` or `pip install -e .`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
