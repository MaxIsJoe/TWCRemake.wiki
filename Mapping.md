# Introduction
![Tom's bar getting mapped in the Godot Engine](https://i.imgur.com/TVVuySa.png)
TWCRemake's maps are meant to be a fresh take on the game's original maps while staying familiar to the general layout of the original game. There are some notes that need to be taken before working on the maps in order to keep everything in sync with the rest of the project's contributors and game's design, In this wiki page you'll know all what's required to keep a map's scene layout clean and functional.

please note that this page will be updated from time to time as the project changes

***

# Scene tree layout

Each scene's nodes needs to be divided in groups, these groups are defined based on their characteristics and uses. 
### Example :
* MapLayout
  * FloorsAndWalls
    * Floor_Tilempa
    * Wall_Tilemap
  * Decor
    * Wall_Torches
    * Solids
      * Tables
    * Interactable_Tilemaps
    * Misc
  * Interactables
    * Doors
* NPCs
  * Friendlies
    * NPC_One
    * NPC_Two
  * Enemies
    * Enemy_One
    * Enemy_Two

Example from the project it self (Diagon Alley) :

![scene tree layout](https://i.imgur.com/UKd68Wc.png)

## Naming

There are some general names that will be re-used for all maps, these names help mappers quickly navigate the scene tree while mapping to quickly find the thing they want to modify

1. **"MapLayout"** : As the name implies, this is used to draw all the map's visuals on it.
2. **"Decor/Props/etc"** : Always a child of MapLayout. Things suchs as Tables, Chairs, paintings, props, etc, are placed here
3. **"Intractables."** : Can be placed outside MapLayout as long there is a good reason, Things such as doors, Teleporters, Buttons, etc, are placed here.
4. **"NPCs"** : This is where all Non-Playable-Characters are placed
5. **"Lights"** : Pre-made lights and Day and Night nodes are placed here


***

# Using : Day and Night Scenes
When creating outside areas mappers will need to add in a scene called "DayAndNight" or "DNN" so outside areas can be effected by the day and night cycle.

### Adding DayAndNight to our scene

Just simply click on the "instance a scene file" (Chainlink icon) button that's next to the "Add Node" button (Plus Icon) then search for "DayAndNight"

![The scene is saved inside /World/ as of October 30th, 2020](https://i.imgur.com/Dl2IBCe.png)

Place the DNN Scene inside a YSort node and now you can start modifying it's scale and properties.

![YSort note housing DNN scenes](https://i.imgur.com/BtMUaqd.png)

### Using DayAndNight scenes correctly

In order for DNN to actually have an effect on the player and the world correctly the mapper needs to adjust the node's index level via a YSort node, this requires some fiddling with the rest of the map's index levels as well but to keep everything the same across all maps the YSort node for DNN scenes always must be -4.

Another thing that's there to mention, some of DNN's properties are exposed for mappers to use, the properties names are pretty much self explanatory but remember that saving a DNN Scene inside of a map causes it to be saved locally inside that map only, if you want your changes to be shared across all maps and nodes you need to open the DNN's scene file and modify it there.

![](https://i.imgur.com/NO1hK5A.png)

# Using : Doors

![Door.tscn](https://i.imgur.com/HY2cTuE.png)

Doors need to be placed correctly on the map's grids so players don't see through the one pixel off hole that bleeds into what's behind the door.

`Is Locked` is the only exposed property at the moment mappers can mess around with, when this is ticked that door can no longer be opened by the player.

To create more doors, mappers will have to create an instance of "Door.tscn" and change the door's sprites. Make sure to set the new door's animated sprites as "Unique" so the changes don't get sent to the main door scene.