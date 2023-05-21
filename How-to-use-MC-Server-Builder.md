

## Build new server


Run  `Minecraft Server Manager.exe` as administrator. Now choose 
`Setup new server ` with pressing 1 and enter. Now write how much RAM you want to use for your server. New window will poput just wait. Now this error will popup but this mean everything alright:

    [21:35:12 ERROR]: Failed to load properties from file: server.properties
    [21:35:12 WARN]: Failed to load eula.txt
    [21:35:12 INFO]: You need to agree to the EULA in order to run the server. Go to eula.txt for more info.

Now press enter and program will continue. Then press enter to accept [Minecraft Server Eula](Eula:%20https://www.minecraft.net/en-us/eula). Now program will ask you for questions about your server. On yes/no questions answear `true`/`false`. 

Possieble answears for no true/false questions:
Which gamemode do you want to set default? 
`survival`, `creative`,`adventure`, `spectator`

How many players can play this server?
max. recomended value: `200`
max. value `2,147,483,647`

Server MOTD (you can keep blank):
There you can use text with [MOTD formating codes](https://minecraft.fandom.com/wiki/Formatting_codes#Use_in_server.properties_and_pack.mcmeta).

Set diffuculty (if you want to set hardcore set hard and you will be asked later if you want hardcore):
There you can set difficulty: `peaceful`, `easy`,`normal`,`hard`
If you want to use hardcore set hard and in next questions you will be asked if you want to set hardcore.

Set maximal render distance:
You can use number between `3`-`32`

Set maximal simulation distance:
You can use number between `3`-`32`

How big spawn protection do you want? (0 for disabled):
 `integrer`
 `0` for disabled


Now you answered questions and you can do first server startup with pressing enter. **It is dont recomended play in this first** startup **because its in administrator permissions**. 

## How to use server
**How to start server:**
You start program. (**Doesnt** start it as administrator. Run as administrator is only needed when creating new server). Then select `start existing server`. Now new window will pop up. This is server console where you can execute commands. You can stop server using `stop` command. When server finish his job after server command executes. You can manage after server command in managment.
