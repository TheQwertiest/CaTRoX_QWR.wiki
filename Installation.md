## Installation

1. Download [latest release](https://github.com/TheQwertiest/CaTRoX_QWR/releases).
1. Unzip archive in your foobar2000 user directory: 
   * Portable installation: installation directory
   * Default installation: %AppData%/foobar2000
1. Download and install all the [required components](#required-components).
1. (Optional) Download and install all the [optional components](#optional-components).
1. Install additional fonts (these are not optional!):  
   They can be either installed from the included 'fonts' directory or downloaded directly from their homepages:
   * Font Awesome (ttf version): http://fontawesome.io/
   * GuiFx v2 (ttf version): http://blog.guifx.com/2009/04/02/guifx-v2-transport-font/
1. Launch foobar2000.
1. Choose Column UI interface.
1. Display > Columns UI > Main: 
   * Miscelanous > Untick 'Show toolbars'
   * FCL importing exporting > Import... > choose 'themes/CaTRoX/theme.fcl'
1. Click OK =)
1. (Optional) Right-click on top of the window (the dark grey part). Frame-style > No border.

## Required components

 - foo_jscript_panel: modified version of marc2003's component (see below), compiled from [https://github.com/TheQwertiest/foo-jscript-panel](https://github.com/TheQwertiest/foo-jscript-panel). Supplied with theme release as separate .zip archive.
 - foo_musical_spectrum: http://wiki.hydrogenaud.io/index.php?title=Foobar2000:Components/Musical_Spectrum_(foo_musical_spectrum)
 - foo_uie_lyrics3: https://www.foobar2000.org/components/view/foo_uie_lyrics3
 - foo_uie_panel_splitter: http://wiki.hydrogenaud.io/index.php?title=Foobar2000:Components_0.9/Panel_Stack_Splitter_(foo_uie_panel_splitter)
 - foo_ui_columns: https://www.foobar2000.org/components/view/foo_ui_columns
 - foo_ui_hacks: http://foobar2000.ru/forum/viewtopic.php?p=44399#p44399
 - foo_youtube: http://fy.3dyd.com/home

These components can't be removed without breaking theme in some way.

Theme relies on several extensions added in the modified version of foo_jscript_panel. Theme can work with original foo_jscript_panel (https://github.com/19379/foo-jscript-panel) as well, but some features will be disabled.

## Optional components

- foo_playcount: https://www.foobar2000.org/components/view/foo_playcount
- foo_utils: http://foosion.foobar2000.org/components/?id=utils
- foo_scrobble: https://github.com/gix/foo_scrobble/

Some features will be unavailable and disabled if these are not installed. But the theme can function fine without them.