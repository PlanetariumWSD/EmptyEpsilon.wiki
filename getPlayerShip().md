[\Functions](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Functions)<br><br>

**getPlayerShip(Index)**

**Description:**<br>
Allows you to get any active player ship and store it in a variable. Use -1 or 1 to get the first ship, 2 to get the second, etc.<br><br>

**Parameters:**<br>
#1) Index -> Active ships according to what order they spawned in.<br>
Integer -> -1 through Most active ship excluding 0.<br><br>

**Example Script:**<br>
function init()

	ship1 = PlayerSpaceship():setTemplate("Atlantis"):setPosition(0,0):setCallSign("ship1")
	ship2 = PlayerSpaceship():setTemplate("Atlantis"):setPosition(0, 500):setCallSign("ship2")
	ship3 = PlayerSpaceship():setTemplate("Atlantis"):setPosition(0, -500):setCallSign("ship3")
	ship4 = PlayerSpaceship():setTemplate("Atlantis"):setPosition(0, 1000):setCallSign("ship4")
	ship5 = PlayerSpaceship():setTemplate("Atlantis"):setPosition(0, -1000):setCallSign("ship5")

	
	DeathShip = getPlayerShip(2)
	
	DeathShip:setHull(0)

end