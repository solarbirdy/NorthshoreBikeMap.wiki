This are old update notes from before I started using the front-page README for that instead.

### As of May 12, 2024, the Greater Northshore map is version 1.1.1, using bike route data set Release 1.0.

Map version 1.1 is the first map release based on the newer vector-based graphics system for drawing all this information, and is a complete redraw of the 1.0 bike route data set and 1.0 version of the map.

While this was mostly done for ease of maintenance - Map 1.0 was drawn entirely in macOS Preview - it also addressed a couple of readability issues, swapping out "fuzzy lines" for difficult/dirt/loose gravel trails in favour of "pattern lines," which turned out to be much easier to detect at all resolutions.

Version 1.1.1, dropped late Friday night, added a simplified version of the City of Seattle legend for use with the City of Seattle map section. 

### As of May 12, 2024, MEGAMAP 1 uses data set version 1.0 (first complete), and is still using the Release 1 bitmap-based Greater Northshore map.

This means it's using the old "fuzzy line" indicator for difficult/dirt/loose gravel trails. It will get updated to use the newer "pattern line" indicator which is legible at much smaller prints and lower resolutions.

I may drop a temporary 1.1 for this using the older (more difficult) tools, but whether I do that or not, I will eventually move the MEGAMAP to the vector based toolset as well. It sounds like it would be easy but there are some actual difficulties, mostly around having to edit a rasterised version of the Seattle map to keep the exploded diagrammes available, and that's harder than you'd think.
