# urllib3 : 2.6.3

This patch is based on urllib3 version 2.6.3, which is available at:
unknown

## Affected CVEs:
- CVE-2026-44431
- CVE-2026-44432
- CVE-2026-97689
- AIKIDO-2026-740601
- CVE-2026-97687
- AIKIDO-2026-499214
- CVE-2026-141414
- CVE-2026-141412
- CVE-2026-141413

## How to Apply:
1. Clone or download the source code for urllib3
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `python -m build` or `pip install -e .`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
