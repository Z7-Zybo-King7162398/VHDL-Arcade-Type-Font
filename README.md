# Arcade Font for VHDL

A 5 × 7 bitmap font for drawing classic arcade-style text in VHDL display projects. Its block letters and digits work well for title screens, menus, scoreboards, and short on-screen prompts.

## Characters

The font includes uppercase letters A–Z, digits 0–9, and a hyphen. Spaces and unsupported characters appear blank.

## Drawing text

Add `arcade_font.vhd` to your design sources and import the package before the design unit that uses it.

```vhdl
use work.arcade_font.all;
```

The `font_pixel` function looks up one pixel within a character. Columns run from 0 to 4, left to right. Rows run from 0 to 6, top to bottom. For example, a renderer can draw the letter A with this assignment:

```vhdl
pixel_color <= text_color when font_pixel('A', glyph_col, glyph_row)
               else background_color;
```

Your renderer chooses the colors, spacing, and scale. Leave one blank column between letters for a simple 6-pixel character advance. To double the text size, draw each font pixel as a 2 × 2 block.
