[\CpuShip](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/CpuShip)
##
**CpuShip:orderFlyFormation(P<SpaceObject> object, sf::Vector2f offset)** <br>

**DESCRIPTION:** <br>
Orders a computer-controlled ship to fly in formation with another vessel. If the CpuShip is not already in formation then the CpuShip will fly towards the vessel.

**PARAMETERS:** <br>
#1) _P<SpaceObject> object_ -> What vessel will the CpuShip follow. This parameter could be whatever SpaceShip object you wish to chose.

#2) _sf::Vector2f offset_ -> The x, y coordinate offset to the when compared to P<SpaceObject> object. Imagine as if each ship is looking straight upwards on a separate plane when you script the mission. Or otherwise once the vessel turns, the entire plane of ships turns instead. This is in the x, y vector setup. See below for more info.

**EXAMPLE SCRIPT:** <br>
-- Orders two CpuShips to fly in formation with me. <br>
player = PlayerSpaceship():setFaction("Human Navy"):setShipTemplate("Atlantis"):setPosition(0, 0) <br>
emergency = CpuShip:setShipTemplate("Phobos T3"):setFaction("Human Navy"):setPosition(1000, 0):orderFlyFormation(player, 1000, 0) <br>
backup = CpuShip:setShipTemplate("Phobos T3"):setFaction("Human Navy"):setPosition(-1000, 0):orderFlyFormation(player, -1000, 0) <br>