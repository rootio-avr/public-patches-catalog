# org.apache.tomcat:tomcat : 11.0.22

This patch is based on org.apache.tomcat:tomcat version 11.0.22, which is available at:
unknown

## Affected CVEs:
- CVE-2026-76183
- CVE-2026-87022
- CVE-2026-101356
- CVE-2026-116830
- CVE-2026-86248
- CVE-2026-78383
- CVE-2026-86350
- CVE-2026-78437
- CVE-2026-59084
- CVE-2026-103119
- CVE-2026-117517
- CVE-2026-75973

## How to Apply:
1. Clone or download the source code for org.apache.tomcat:tomcat
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `mvn clean package` or `gradle build`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
