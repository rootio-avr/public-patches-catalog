# clamav : 0.103.10+dfsg-0+deb11u1.aikido.2

This patch is based on clamav version 0.103.10+dfsg-0+deb11u1.aikido.2, which is available at:
https://sources.debian.org/src/clamav/0.103.10+dfsg-0+deb11u1/

## Affected CVEs:
- CVE-2026-20213
- CVE-2026-20347
- CVE-2026-20348
- CVE-2026-20215
- CVE-2026-20244
- CVE-2026-20346
- CVE-2026-20345
- CVE-2026-20217
- CVE-2026-20243
- CVE-2026-20339
- CVE-2026-20214

## How to Apply:
1. Obtain the source package: `apt source clamav`
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `dpkg-buildpackage -us -uc`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
