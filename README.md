# Snake Arcade 5x7 Font

This repository archives the VHDL bitmap font used for the title, menus, button legend, and score in Group 25's EE478 Snake Arcade game on the Digilent Zybo Z7-10. The file was copied from the completed game's rtl directory. The original glyph designer is undocumented.

## Using the font

Add arcade_font.vhd as a VHDL design source and import the package with the following line.

```vhdl
use work.arcade_font.all;
```

Call font_pixel(ch, col, row) with a character and a position within its glyph. Columns 0 through 4 run from left to right. Rows 0 through 6 run from top to bottom. A true result selects the text color. A false result leaves the background visible.

The package defines A through Z, 0 through 9, and the hyphen. Other characters and positions outside the glyph return false. The game renderer handles character spacing, scaling, and color.
