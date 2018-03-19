[\Space Object](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/SpaceObject)

**WarpJammer(float Range)**

**Description:**<br>
This is a separate object. The object will prevent any ships from jumping in that area.

**Parameters:**<br>
#1) float Range -> This is how large the area that is affected will be

**Example Script:**<br>
--Name: Function Tester

`function init()`<br>
	`warjam= WarpJammer():setRange(1000):setPosition(1000,1000)`<br>
`end`<br>