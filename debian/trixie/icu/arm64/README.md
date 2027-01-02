# icu : 76.1-4.aikido.1

This patch is based on icu version 76.1-4.aikido.1, which is available at:
https://sources.debian.org/src/icu/76.1-4/

## Affected CVEs:
- CVE-2026-137326

## How to Apply:
1. Obtain the source package: `apt source icu`
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `dpkg-buildpackage -us -uc`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
