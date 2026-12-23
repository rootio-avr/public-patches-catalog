# imagemagick : 8:6.9.11.60+dfsg-1.6+deb12u16.aikido.71

This patch is based on imagemagick version 8:6.9.11.60+dfsg-1.6+deb12u16.aikido.71, which is available at:
https://sources.debian.org/src/imagemagick/8:6.9.11.60+dfsg-1.6+deb12u16/

## Affected CVEs:
- CVE-2023-34152
- CVE-2026-119123
- CVE-2026-66011
- CVE-2026-140370
- CVE-2026-140374
- CVE-2026-140372
- CVE-2026-140373
- CVE-2026-140378
- CVE-2026-151153
- CVE-2026-151767
- CVE-2026-140364
- CVE-2026-140360

## How to Apply:
1. Obtain the source package: `apt source imagemagick`
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `dpkg-buildpackage -us -uc`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
