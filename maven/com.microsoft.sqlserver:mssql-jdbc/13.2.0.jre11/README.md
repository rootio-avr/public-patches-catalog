# com.microsoft.sqlserver:mssql-jdbc : 13.2.0.jre11

This patch is based on com.microsoft.sqlserver:mssql-jdbc version 13.2.0.jre11, which is available at:
unknown

## Affected CVEs:
- CVE-2025-59250

## How to Apply:
1. Clone or download the source code for com.microsoft.sqlserver:mssql-jdbc
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `mvn clean package` or `gradle build`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
