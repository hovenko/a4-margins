# A4 Printable Area Test

A minimal PostScript test sheet for finding the actual printable area (margins) and checking feed alignment on A4 (210 × 297 mm) printers.

Draws concentric frames **1–10 mm** from each page edge (thicker lines at 5 mm and 10 mm) with labels centered directly on each line, plus a center cross for checking offset/skew.

## Usage

### 1. Generate PDF (optional)
```bash
ps2pdf -sPAPERSIZE=a4 a4-margins.ps a4-margins.pdf
```

### 2. Print without scaling
**CUPS (Linux/macOS):**
```bash
lp -d <printer-name> -o media=A4 -o fit-to-page=false -o scaling=100 a4-margins.ps
```
*(Add `-o raw` to bypass driver margins on PostScript-capable printers and test hardware limits.)*

**PDF Viewer:**
Print `a4-margins.pdf` at **100% / Actual size** (disable "Fit to page").

## How to measure
1. Check the outermost frame that prints completely without clipping on each side.
2. Measure with a ruler from the physical paper edge to the 10 mm frame (should be exactly `10.0 mm`) to detect paper feed offset or skew.
3. Repeat for different paper trays or duplex printing if needed.


## Test Results

| Printer | Date | Paper | Print config / flags | First visible frame | Measured notes |
| :--- | :--- | :--- | :--- | :--- |
| Brother HL-L8260CDW | 2026-12-17 | A4 | printer defaults | 5 mm (all edges) | Slight skew on paper feed; consistent with ~4.23 mm driver margin |
| Brother HL-L8260CDW | 2026-12-17 | A4 | CUPS -o raw | 4 mm (bottom), 5 mm (top/left/right) | Paper guides tightened; bottom edge reaches 4 mm line |
|  |  |  |  |  |
|  |  |  |  |  |


## License
MIT