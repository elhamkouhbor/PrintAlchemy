# Third-party notices

Elham Print Alchemy bundles the following software. Nothing is fetched at run time.

| Package | Licence | Use |
| --- | --- | --- |
| React, React DOM | MIT, © Meta Platforms, Inc. and affiliates | user interface |
| pdf-lib 1.17.1 | MIT, © 2019 Andrew Dillon | PDF export (loaded with the Export dialog) |
| PDF.js (pdfjs-dist 5.4.624) | Apache License 2.0, © Mozilla Foundation | PDF import (loaded only when a PDF is opened). Licence text: `LICENSE-APACHE-2.0.txt` |
| DOMPurify 3.2.6 | Apache License 2.0 or MPL 2.0, © Cure53 and other contributors | second pass of SVG sanitising (used under Apache 2.0) |
| lucide-react | ISC, © Lucide Contributors (portions © Cole Bemis, MIT) | interface icons |

## From Elham's own tools

- The untrusted-SVG sanitizer, the SVG physical size logic, the mask coverage rule, the PNG resolution
  writer and the ZIP writer come from Elham Fold Studio (MIT, © Elham Kouhbor).
- The i18n, theme, help and tooltip modules come from Elham Color Lab (MIT, © Elham Kouhbor).

## Studied, not bundled

The effect engine is original code. These projects and papers were studied for its methods (see `docs/RESEARCH.md`):

- Clarity (MIT, © Clark Lavery): height map to normal map conventions and relighting.
- copperplate (MIT, © anzal1): metal tone ramps (shadow, highlight, sheen) and lighting with SVG filter primitives.
- SDFMaker (MIT, © Job Talle): signed distance fields for smooth edges.
- P. F. Felzenszwalb and D. P. Huttenlocher, *Distance Transforms of Sampled Functions*, Theory of Computing 8 (2012):
  the exact Euclidean distance transform.
