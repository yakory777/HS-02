# HS-02 modern UI fonts

`gen_modern_font.py` bakes the fonts in `fonts/` into
`source/Core/Threads/UI/drawing/color_160x80/Hs02ModernFont.hpp` for the colour
home / soldering / sleep screens (`draw_home_gauge.cpp`).

- Big digits and values: Inter (SIL OFL 1.1, see `OFL.txt`).
- Small text (status, hints, menu): [Ark Pixel](https://github.com/TakWolf/ark-pixel-font) 10px and 12px
  proportional, release 2026.11.10 (SIL OFL 1.1, see `OFL-ArkPixel.txt`).

`small_glyphs.txt` (plain `#`/`.` bitmaps) takes precedence over both: it holds the value glyphs that Inter
renders badly and the characters Ark Pixel lacks (`›`, `−`).

Re-run it after changing `small_glyphs.txt` or any text in `Hs02UiStrings.hpp` (only the glyphs used there
are embedded):

```sh
pip install freetype-py
python3 tools/hs02-ui-fonts/gen_modern_font.py
```

Language: Russian by default; define `HS02_UI_LANG_EN` (in `Hs02UiStrings.hpp` or via
CFLAGS) for English, then re-run the generator.
