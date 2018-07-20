## Config File Changes 
        AMP
		Opened Router Port 25565 (Default Minecraft Port)
		Modify server.properties
			online-mode=false
			level-type=lostcities_bop		
		Modify Server Settings in Admin Console to 
                        ServerType = ForgeMod	
                        Memory = 4096
                Java Arguments (For Slower PCs)
                       -Dfml.readTimeout=120
        Firewall Inbound
		Port:25565
        Lostcities general.cfg
		deafaultProfile=chisel

recipes.addShaped(<cfm:fire_pit_on>, [[null, <minecraft:flint_and_steel>, null], [<ore:slabWood>, <ore:slabWood>, <ore:slabWood>]]);
---	

Server Commands
* /scoreboard objectives add Deaths deathCount
* /scoreboard objectives setdisplay sidebar Deaths
* /scoreboard players reset Deaths
* /scoreboard players reset *
* /scoreboard objectives add KillCount totalKillCount
* /scoreboard objectives setdisplay sidebar KillCount

	
