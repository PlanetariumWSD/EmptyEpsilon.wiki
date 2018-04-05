[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## CpuShip
CpuShips are AI controlled ships. They can get different orders. <br> Example: CpuShip():setTemplate("Fighter"):setPosition(random(-10000, 10000), random(0, 3000)):setFaction("Human Navy"):orderRoaming():setScanned(true)<br><br>


Subclass of: SpaceShip<br><br><br>



**CpuShip:setAI(string new_ai)**<br>
Switch the AI to a different type. AI can be set per ship, or left per default which will be taken from the shipTemplate then.<br><br>


**CpuShip:orderIdle()**<br>
Order this ship to stand still and do nothing.<br><br>


**CpuShip:orderRoaming()**<br>
Order this ship to roam around the world and attack targets<br><br>


**CpuShip:orderStandGround()**<br>
Order this ship to stand still, but still target and try to hit nearby enemies<br><br>


**CpuShip:orderDefendLocation(sf::Vector2f position)**<br>
Order this ship to defend a specific location. It will attack enemies near this target.<br><br>


**[CpuShip:orderDefendTarget(P<SpaceObject> object)](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/SpaceShip:orderDefendTarget())**<br>
Order this ship to defend a specific object. It will attack enemies near this object.<br><br>


**[CpuShip:orderFlyFormation(P<SpaceObject> object, sf::Vector2f offset)](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/CpuShip:orderFlyFormation())**<br>
Order this ship to fly in formation with another ship. It will attack nearby enemies.<br><br>


**[CpuShip:orderFlyTowards(sf::Vector2f target)](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/%5CCpuShip():orderFlyTowards())**<br>
Order this ship to fly to a location, attacking everything alogn the way.<br><br>


**CpuShip:orderFlyTowardsBlind(sf::Vector2f target)**<br>
Order this ship to fly to a location, without attacking anything<br><br>


**CpuShip:orderAttack(P<SpaceObject> object)**<br>
Order this ship to attack a specific target. If the target is destroyed it will fall back to roaming orders.<br><br>


**CpuShip:orderDock(P<SpaceObject> object)**<br>
Order this ship to dock at a specific object (station or otherwise)<br><br>

