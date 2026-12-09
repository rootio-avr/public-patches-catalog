# org.postgresql:postgresql : 42.7.4

This patch is based on org.postgresql:postgresql version 42.7.4, which is available at:
unknown

## Affected CVEs:
- CVE-2026-42198
- CVE-2025-49146
- CVE-2026-54291
- CVE-2026-134844
- CVE-2026-134843
- CVE-2026-134848
- CVE-2026-134842
- CVE-2026-134841
- CVE-2026-134845

## How to Apply:
1. Clone or download the source code for org.postgresql:postgresql
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `mvn clean package` or `gradle build`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
