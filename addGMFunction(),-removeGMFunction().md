[\Functions](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Functions)

**addGMFunction(name, function)**
**,  removeGMFunction(name)**

**Description:**<br>
Adds a button to the Game Master's console that runs a function.
<br>

**Parameters:**<br>
#1: name -> What words will appear on the button. Has to be unique<br>
"string" -> The name of the button.<br>

#2: function -> What you want the button to do.<br>
function<br>

**Example Script**<br>
addGMFunction("Spawn Enemy", function()<br>
        ship = CpuShip():setTemplate(Atlantis):setFaction(Kraylor)<br>
end)<br>
<br>


**removeGMFunction(name)**<br>

**Description:**<br>
Removes a button from the GM's console. Function name is case sensitive!<br><br>

**Parameters:**<br>
#1: name -> The name of the button you want to remove. Has to be exactly like the name of the button.<br>
"string"<br><br>

**Example Script:**<br>
removeGMFunction("Spawn Enemy")<br>
end<br>



