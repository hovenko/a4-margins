# A4 Printable Area Test

A minimal PostScript test sheet for finding the actual printable area (margins), checking feed alignment/skew, and verifying scaling on A4 (210 × 297 mm) printers.

Includes:
- **Full-width/full-height margin lines** at **1–10 mm** from every edge (thicker lines at 5 mm and 10 mm) with labels centered directly on each line.
- **Edge-to-edge reference lines** along the center and **50 mm** from each edge, with **0.5 mm ticks** inside the margin zone (`0.5–9.5 mm`) for fine measurement of where clipping occurs.
- **Scaling check:** distance between the 50 mm reference lines should measure exactly `110 mm` (L–R) × `197 mm` (T–B).

![A4 Printable Area Test Preview](a4-margins-preview.png "A4 Printable Area Test Preview")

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

1. Check the outermost continuous line (and `0.5 mm` tick) that prints without clipping on each side.
2. Compare the cutoff across the three reference lines (`50 mm`, center, and opposite `50 mm`) to detect paper feed offset or skew.
3. Measure with a ruler from the physical paper edge to the 10 mm line (should be `10.0 mm`) and between the 50 mm lines (`110 × 197 mm`).
4. Repeat for different paper trays or duplex printing if needed.

## Test Results

| Printer | Date | Paper | Print config / flags | First visible line | Measured notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Brother HL-L8260CDW | 2026-12-17 | A4 | `driver default` | 5 mm (all edges) | Slight skew (paper guides were loose); consistent with ~4.23 mm margin |
| Brother HL-L8260CDW | 2026-12-17 | A4 | `CUPS -o raw` | 4 mm (bottom), 5 mm (top/left/right) | Paper guides tightened; bottom edge reaches 4 mm line |

## License

MIT