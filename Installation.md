## Prerequisites

 - Windows 7 or later.
 - Internet Explorer 9 or later.
 - foobar2000 v1.3.17 or later.
 - Desire to improve your fb2k looks!

## Installation

1. Download the [latest theme release](https://github.com/TheQwertiest/CaTRoX_QWR/releases/latest).
1. Unzip archive in your foobar2000 installation directory (e.g. X:\foobar2000\themes\CaTRoX).
1. Download and install all the [required components](#required-components) ([instructions](http://wiki.hydrogenaud.io/index.php?title=Foobar2000:How_to_install_a_component) on how to install a component).
1. (Optional) Download and install all the [optional components](#optional-components).
1. Install additional fonts:  
   They can be either installed from the included 'fonts' directory or downloaded directly from their homepages:
   * Font Awesome (ttf version): http://fontawesome.io
   * GuiFx v2 (ttf version): http://blog.guifx.com/2009/04/02/guifx-v2-transport-font
1. Launch foobar2000.
1. Choose Column UI interface.
1. Display > Columns UI > Main: 
   * Miscelanous > Untick 'Show toolbars'
   * FCL importing exporting > Import... > choose 'themes/CaTRoX/theme.fcl'
1. Click OK =)
1. (Optional) Right-click on top of the window (the dark grey part). Frame-style > No border.

## Required components

 - foo_jscript_panel: modified version of marc2003's component (see note below), compiled from [https://github.com/TheQwertiest/foo_spider_monkey_panel/tree/modded_2_0](https://github.com/TheQwertiest/foo_spider_monkey_panel/tree/modded_2_0). Supplied with theme release as a separate [.zip archive](https://github.com/TheQwertiest/CaTRoX_QWR/releases/download/v4.3.0/foo_jscript_panel_modded_2.1.4.zip).
 - foo_musical_spectrum: http://wiki.hydrogenaud.io/index.php?title=Foobar2000:Components/Musical_Spectrum_(foo_musical_spectrum)
 - foo_uie_lyrics3: https://www.foobar2000.org/components/view/foo_uie_lyrics3
 - foo_uie_panel_splitter: http://foo2k.chottu.net ([backup link](https://hydrogenaud.io/index.php/topic,114249.0.html))
 - foo_ui_columns: https://www.foobar2000.org/components/view/foo_ui_columns
 - foo_ui_hacks: http://foobar2000.ru/forum/viewtopic.php?p=44399#p44399
 - foo_youtube: http://fy.3dyd.com/home   

These components can't be removed without breaking the theme in some way.

Theme relies on several extensions added in the modified version of foo_jscript_panel. Theme will work with original foo_jscript_panel (https://github.com/marc2k3/foo_jscript_panel), but some features will be disabled.

## Optional components

- foo_playcount: https://www.foobar2000.org/components/view/foo_playcount
  - Displays track play count and makes possible to view and set track rating from [Playlist Panel](https://github.com/TheQwertiest/CaTRoX_QWR/wiki/Playlist-panel#row).  
- foo_enhanced_playcount: https://www.foobar2000.org/components/view/foo_enhanced_playcount
  - Changes track play count behavior: it will display maximum between Last.FM scrobble count and local play count. Should be used together with foo_playcount.  
- foo_scrobble: https://github.com/gix/foo_scrobble
  - Last.FM scrobbler. Scrobbling can be toggled from [Top Panel](https://github.com/TheQwertiest/CaTRoX_QWR/wiki/Full-mode#top-panel).
- foo_utils: http://foosion.foobar2000.org/components/?id=utils
  - Adds ability to make playlists read-only, which is accessible from [Playlist Manager](https://github.com/TheQwertiest/CaTRoX_QWR/wiki/Playlist-panel#playlist-manager).   

Features described above will be unavailable and disabled if these components are not installed, but the theme will still work fine without them.