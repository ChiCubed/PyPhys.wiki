# Units in PyPhys
In PyPhys, everything is (currently) in 2 dimensions. Thus, physics has to be ported over from the four dimensional space-time of the universe. As such, I have changed some units for this program that will make calculations much easier.

### PyGame vs PyPhys
In PyGame, units are pixels starting from the top left corner of the window. The point (9,9) would then be ten pixels to the right and ten pixels down from the top left corner. In an 800 by 600 screen, this would be ten pixels to the right and 790 from the bottom left.

In PyPhys, however, the coordinate system starts from the bottom left. This is in keeping with many popular mathematical standards as well as in keeping with common sense - it makes sense for gravity to be negative, which is commonly perceived as 'down'. This requires a bit of messing around with, but my code handles all of that. In PyPhys, the coordinates are also in metres, not pixels, so a Camera class is used with a zoom parameter, which defines the number of pixels per metre.

### Physics units
In PyPhys, some units do not have to be changed from our three-dimensional world - they do not contain any three-dimensional units. For example, a newton is still the force required to move a kilogram a metre per second per second, and mass is still measured in kilograms. However, other units, such as density, must be changed. This is fairly intuitive - density is reduced from kg / m<sup>3</sup> to kg / m<sup>2</sup>, and the same rule applies to every other dimension that does not make sense in 2D.