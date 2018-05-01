[\Table of Contents](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Script-Reference-Guide)
## SupplyDrop
Subclass of: SpaceObject<br><br><br>



**SupplyDrop:setEnergy(float amount)**<br>
Adds a set amount of energy to the ship that receives the supply drop. <br>
<u>-Example:</u> SupplyDrop:setEnergy(500)<br><br>


**SupplyDrop:setWeaponStorage(EMissileWeapons weapon, int amount)**<br>
Adds a set number of a set type of weapon to the ship that receives the supply drop. Call this multiple times to add more types of weapons.<br>
<u>-Example:</u> SupplyDrop:setWeaponStorage("HVLI", 10)<br><br>

