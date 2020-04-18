## Build List
[[3284]](#3284) - [[3262]](#3262) - [[3214]](#3214)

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