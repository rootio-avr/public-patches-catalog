# org.apache.spark:spark : 3.5.8

This patch is based on org.apache.spark:spark version 3.5.8, which is available at:
unknown

## Affected CVEs:
- CVE-2026-76184
- CVE-2026-95533
- CVE-2026-18660
- CVE-2026-19203
- CVE-2026-10050
- CVE-2026-77711

## How to Apply:
1. Clone or download the source code for org.apache.spark:spark
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `mvn clean package` or `gradle build`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
