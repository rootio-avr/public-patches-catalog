# gstreamer1.0 : 1.26.2-2.aikido.2

This patch is based on gstreamer1.0 version 1.26.2-2.aikido.2, which is available at:
https://sources.debian.org/src/gstreamer1.0/1.26.2-2/

## Affected CVEs:
- CVE-2026-125704
- CVE-2026-145199

## How to Apply:
1. Obtain the source package: `apt source gstreamer1.0`
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `dpkg-buildpackage -us -uc`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
