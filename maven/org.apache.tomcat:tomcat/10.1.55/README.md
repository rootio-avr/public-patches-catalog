# org.apache.tomcat:tomcat : 10.1.55

This patch is based on org.apache.tomcat:tomcat version 10.1.55, which is available at:
unknown

## Affected CVEs:
- CVE-2026-65182
- CVE-2026-65905
- CVE-2026-68525
- AIKIDO-2026-388833
- AIKIDO-2026-116174
- AIKIDO-2026-915093
- CVE-2026-53404
- CVE-2026-55276
- AIKIDO-2026-988180
- CVE-2026-65637
- AIKIDO-2026-143672
- CVE-2026-118028

## How to Apply:
1. Clone or download the source code for org.apache.tomcat:tomcat
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `mvn clean package` or `gradle build`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
