[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## Nebula

Subclass of: SpaceObject

**Nebula():setPosition(sf::Vector2f v)**<br>

**Description:**<br>
Create a nebula that makes it hard to send signals through.<br><br>

**Parameters:**
#1) setPosition(sf:Vector2f v) -> This will "tell" the nebula where to be placed.<br>
sf:vector2f v -> This is simply the x, y cooridinates.

**Sample Script:**<br>
`function init()`<br>
	`Nebula():setPosition(0,0)`<br>
`end`<br>