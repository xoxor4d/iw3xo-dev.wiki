## Build List
[[3386]](#3386) - [[3369]](#3369) - [[3333]](#3333) - [[3284]](#3284) - [[3262]](#3262) - [[3214]](#3214)

<a name="3386"></a>
## Build [[3386]](https://github.com/xoxor4d/iw3xo-dev/releases/tag/3386)
__[General]__
> * Added dvar r_aspectRatio_custom (21:9 = 2.333) -> Use r_aspectRatio "custom" to enable
> * Automatically load xcommon_iw3xo_addon.ff if found in zone/language (user fastfile to overwrite loaded assets)
> * cubeMapShot command fixed (disable r_smp_backend when using it)

__[Map Export]__
> * Fixed brush indices drawing when using r_drawCollision_brushIndexVisible
> * Minor fixes to texture scaling when exporting maps
> * Use dvar mapexport_brush5Sides to export brushes with only 5 sides
> * All IW3xo created files will now be placed in their respective directories in root/iw3xo/

__[ImGui / Ocean Shader]__
> * Implemented Ocean tab to tweak ocean shader settings in realtime
> * Use the export button to export shader settings
> * Shaders needs preprocessor #define USE_CUSTOM_CONSTANTS for this to work
> * Visit https://xoxor4d.github.io/projects/cod4-ocean/

__[Shader Overlays]__
> * xo_shaderoverlay can now be set to custom (define postfx material with xo_shaderoverlay_custom)
> * Added dvar xo_shaderdbg_matrix to debug transformation matrices

---

<a name="3369"></a>
## Build [[3369]](https://github.com/xoxor4d/iw3xo-dev/releases/tag/3369)
__[General]__
> * shortcut ALT + Enter now works without developer mode
> * some dvar mins/maxs have been changed (mainly collision and shader dvars)
> * collision hud now uses the correct dvar to determine its color
> * fixed a visual issue with weapon bullet spread
> * some changes to dvar mins and maxs (mostly postfx shaders and debug collision)

__[Menus]__
> * rawfile menu loading [/menu_loadlist_raw <menulist_name.txt>] (needs fs_usedevdir enabled)
> * open any loaded menu by name [/menu_open <menu_name>, /menu_open_ingame <menu_name>]
> * close any loaded menu by name [/menu_closebyname <menu_name>]
> * Menu Exporter [/menu_export, /menu_list ...] ((c) SheepWizard)
> * menu_loadlist_raw no longer drops the player when it was unable to find specified menu

__[Menus]__
> * implemented ImGui (currently needs <r_d3d9ex> to be enabled)
> * theres now a devgui for most of the dvars that where added [/devgui]
> * imgui demo menu [/devgui_demo]

---

<a name="3333"></a>
## Build [[3333]](https://github.com/xoxor4d/iw3xo-dev/releases/tag/3333)
__[General]__
> * Increased asset pools (c) IW4x
> * Usage of <xo_shaderoverlay> now disables <r_glow_allowed>
> * Refactoring


__[Renderer]__
> * r_d3d9ex [enables extended dx9 interface (on by default)] (c) IW4x
> * Fixed invalid sampler crashes when drawing debug polygons
> * Increased performance when using unlit debug polygons (r_drawCollision_polyLit 0)


__[Map Export]__
> * fixed brushmodel exporting
> * now skipping brushes with more then 128 points
> * play with <mapexport_brushEpsilon1/2> and <mapexport_brushMinSize> to export smaller but prob. invalid brushes


__[Console]__
> * fixed matchbox-values
> * re-added dvars <xo_conhintBoxTxtColor ...>

---

<a name="3284"></a>
## Build [[3284]](https://github.com/xoxor4d/iw3xo-dev/releases/tag/3284)
__[General]__
> * Fixed font size issues  
> * Borderless fullscreen (r_noborder + vid_xpos/ypos 0) (c) IW4x  

__[Movement]__
> * pm_debug_drawAxis [Draw axial information (Axis/Fps Zones)]  
> * pm_debug_drawAxis_radius [Radius of axis/zones circle]  
> * pm_debug_drawAxis_height [Height offset (from player origin)]  
> * pm_debug_drawAxis_col125/250/333 [Color of zone]  

---

<a name="3262"></a>
## Build [[3262]](https://github.com/xoxor4d/iw3xo-dev/releases/tag/3262)
__[Map-Export]__
> * Fixed some texture scale issues  
> * Fixed some texture scale issues  
> * Exporter now writes brush contents    
> * Some brushside generation fixes  
> * Selection feature [Export only certain parts of the map by defining a bounding box]  

> * mapexport_selectionMode  [Enables selection mode]
> * mapexport_selectionAdd     [Adds a point to the bounding box (needs 2 in total)]
> * mapexport_selectionClear   [Reset bounding box]

> * mapexport_brushMinSize   [Only export complex brushes if their diagonal length is greater then this]
> * mapexport_brushEpsilon1  [Brushside generation epsilon 1 (adv. only)]
> * mapexport_brushEpsilon2  [Brushside generation epsilon 2 (adv. only)]

__[UI]__
> * added changelog to the main menu  
 
---

<a name="3214"></a>
## Build [[3214]](https://github.com/xoxor4d/iw3xo-dev/releases/tag/3214)
__[Map-Export]__
> * Fixed an access violation that could occur while getting brush indices from clipmap->leafbrushNodes[node].data.leaf.brushes (unfinished but fixes it for now)  
> * Added brushmodel support

__[PM_Movement]__
> * Changed default value for "pm_cpm_useQuakeDamage" to false (dvar influences stock rocket jumping)  