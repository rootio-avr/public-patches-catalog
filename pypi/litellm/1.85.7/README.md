# litellm : 1.85.7

This patch is based on litellm version 1.85.7, which is available at:
unknown

## Affected CVEs:
- GHSA-p8hg-wgxh-3m7x
- GHSA-6g5v-v6mm-qqfv
- GHSA-pr9m-xfj5-j534
- GHSA-9wxp-g93x-vmcv
- GHSA-w3rf-r5cc-8jcg

## How to Apply:
1. Clone or download the source code for litellm
2. Apply the patch: `patch -p1 < diff.patch`
3. Build the package: `python -m build` or `pip install -e .`

## License:
This patch is provided under GPLv3, in compliance with the original license of the package.
The full GPLv3 license can be found at: https://www.gnu.org/licenses/gpl-3.0.txt
