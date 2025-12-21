# dgrx

Apple II Double Lo-Res Graphics Extension

## APIs

- init
- exit
- cls
  - color
- plot
  - x1, y1, color
- hline
  - x1, x2, y1, color
- vline
  - y1, y2, x2, color
- rect
  - x1, y1, x2, y2, color
- fillrect
  - x1, y1, x2, y2, color
- pixmap
  - x1, y1, x2, y2, src
- bitmap
  - x1, y1, x2, y2, src, color
- putc
  - x1, y1, color, ch
- puts
  - x1, y1, color, src

### Pixmap(color sprite)

- 1 byte per pixel
  - lo-nibble is color
  - hi-nibble is mask(0: transparent, others: opaque)

### Bitmap(monochrome sprite)

- 1 bit per pixel
  - 0: transparent
  - 1: opaque

### Fonts

- 4x6 bitmap
- 3x5 bounding box
- 3 bytes per glyph
- $20..$7F ASCII character glpyhs

## AppleSoft Basic Extension with `&` Prefix

- &GR - init
- &TEXT - exit
- &HOME - cls
- &PLOT x1,y1 - plot
- &HLIN x1,x2 AT y1 - hline
- &VLIN y1,y2 AT x1 - vline
- &R x1,y1,x2,y1 - rect
- &F x1,y1,x2,y2 - fillrect
- &XDRAW src TO x1,y1,x2,y2 - pixmap
- &DRAW src TO x1,y1,x2,y2 - bixmap
- &PRINT number - putc
- &PRINT string - puts
  - NOTE: no `;` and `,` support. use `+` for concatenation.
- &COLOR=color
- &HTAB x1
- &VTAB y1

## Demo

- [Download dgrx.dsk](/dgrx.dsk) and run on your Apple IIe(or later) or Emulator
- [Run on Browser with Apple2ts Emulator](https://apple2ts.com/#https://github.com/iolo/a2dgrx/raw/refs/heads/main/dgrx.dsk)

---
May the **SOURCE** be with you!
