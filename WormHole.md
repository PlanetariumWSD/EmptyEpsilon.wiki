[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
<br>
**WormHole:setTargetPosition(x,y)**<br>

**Description:**<br>
Create a wormhole that will teleport anything to another area<br><br>

**Parameters:**<br>
#1) setPosition(x,y) -> This will place the wormhole in a certain location.<br><br>
#2) setTargetPosition(x,y) -> This will tell where to teleport the object to.<br><br>
#Note) sf: :Vector2f v -> This is the variable that is used to be in place of x,y.<br><br>

**Sample Script:**<br>
`function init()`<br>
`Wormhole():setPosition(2000,2000):setTargetPosition(0,0)`<br>
`end`
