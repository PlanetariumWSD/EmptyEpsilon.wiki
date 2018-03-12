[\Functions](https://github.com/PlanetariumWSD/EmptyEpsilon/wiki/Functions)

**playSoundFile("FileName")**

**Description:**
<br>Able to play a sound file(.wav, .ogg, .flac) out of the server. File has to be in the resource folder. Has to include full name including the extension name.

**Parameters:**
<br>#1: FileName -> what file you want to play.
<br>"string" -> "StarWarsKlaxon.ogg"

**Example Script:**
function init()

	player = PlayerSpaceship():setTemplate("Atlantis"):setFaction("Human Navy")

	sound = false
	player:addCustomButton("Relay","Red Button" ,"Red Alert",function()
		if sound == false then	
	           Sound_Timer = 6
	           playSoundFile("SW-RedAlertAlarm.ogg")
                   sound = true
	        end
	end)
	player:addCustomButton("Relay","Green Button" ,"Green Alert",function()
		if sound == true then
		      sound = false
	        end
	end)
end
