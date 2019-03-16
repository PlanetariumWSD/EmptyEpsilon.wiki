[\PlayerSpaceship](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/PlayerSpaceship)
##
**PlayerSpaceship:addCustomButton(ECrewPosition position, string name, string caption, ScriptSimpleCallback callback)**

**DESCRIPTION:** <br>
Add a custom crew console button that runs a function.

**PARAMETERS:** <br>
#1) _ECrewPosition position_ -> what console gets the button. <br>
"string"-> Relay, Helms, Weapons, Engineering (also shows on Engineering+), Single (Single Pilot), Database <br>
note: invalid-> Science, DamageControl, Tactical, Operations

#2) _string name _-> Internal script object name of the button. <br>
Useful for removal of button via script. (See PlayerSpaceship:removeCustom(string name))
"string" <br>
note: all buttons must have unique names.

#3) _string caption_ -> Button Label as seen in game in all caps. <br>
"string"

#4) _ScriptSimpleCallback callback_ -> The next lines are what the button does.<br>
function() <br>
Your script here  <br>
end)  <br>
Note: this function block will only run once for every button press. i.e - the block will not run continuously by holding the button down.

**EXAMPLE SCRIPT:** <br>

`//Will display a button (WINGMEN ON ME) on the single pilot console to order CPU fighters to defend player.` <br>

`playerFighter = PlayerSpaceship():setFaction("Human Navy"):setTemplate("Atlantis"):setCallSign("Apollo"):setPosition(0, 0)` <br>
`cpuFighter1 = CpuShip():setFaction("Human Navy"):setTemplate("MT52 Hornet"):setScanned(true):setPosition(0, 1000)` <br>
`cpuFighter2 = CpuShip():setFaction("Human Navy"):setTemplate("MT52 Hornet"):setScanned(true):setPosition(1000, 1)` <br>
`cpuFighter3 = CpuShip():setFaction("Human Navy"):setTemplate("MT52 Hornet"):setScanned(true):setPosition(1000, 1000)` <br>

`playerFighter:addCustomButton("Single", "defendPlayerButton", "Wingmen ON ME", function()` <br>
`cpuFighter1:orderDefendTarget(Player)` <br>
`cpuFighter2:orderDefendTarget(Player)` <br>
`cpuFighter3:orderDefendTarget(Player)` <br>
`end)`
