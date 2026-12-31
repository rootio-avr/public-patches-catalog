# org.bouncycastle:bc-java : 1.84

This patch is based on org.bouncycastle:bc-java version 1.84, which is available at:
unknown

## Affected CVEs:
- CVE-2026-8763
- CVE-2026-13506
- AIKIDO-2026-986001
- AIKIDO-2026-520661
- AIKIDO-2026-433383
- AIKIDO-2026-553391
- CVE-2026-12860

## How to Apply:
1. Clone or download the source code for org.bouncycastle:bc-java
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `mvn clean package` or `gradle build`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
