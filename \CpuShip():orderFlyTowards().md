[\CpuShip](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/CpuShip)
##
**CpuShip():orderFlyTowards(sf::Vector2f target)**

**DESCRIPTION:** <br>
Order a CpuShip to fly towards some location on the coordinate grid

**PARAMETERS:** <br>
#1) sf::Vector2f target -> The location you wish for the CpuShip to fly towards
vector -> x-coordinate, y-coordinate

**EXAMPLE SCRIPT:** <br>
enemy = CpuShip():setShipTemplate("Dreadnought"):setPosition(random(-10000, 10000), random(-10000, 10000))
enemy:orderFlyTowards(0, 0)