# gcc-12 : 12.2.0-14+deb12u1.aikido.5

This patch is based on gcc-12 version 12.2.0-14+deb12u1.aikido.5, which is available at:
https://sources.debian.org/src/gcc-12/12.2.0-14+deb12u1/

## Affected CVEs:
- CVE-2026-102010
- CVE-2026-95619
- CVE-2026-114690
- CVE-2026-114691

## How to Apply:
1. Obtain the source package: `apt source gcc-12`
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `dpkg-buildpackage -us -uc`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
