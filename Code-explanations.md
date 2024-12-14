This page is meant to help contributors understand how the code works. It should hopefully give a good summary of how the game's code works internally.<br>
<br>
This guide is not perfect! Please let me know in any way if you need more explanations on some part of the code.<br>
<br>
## Main scene
When running the game, the main scene (``main.tscn``) runs. This scene encapsulates data that needs to be preserved between scenes: the player lobby data (``players.gd``), the chat data (``chat.gd``) and the game rules (``game_rules.gd``). The main scene is responsible for scene transitions between main menu and gameplay.<br>
<br>
## Player vs GamePlayer vs Country
There are two different classes to represent a player.<br><br>
The Player class (``player.gd``) represents a human player as part of a player lobby. The Players class (``players.gd``) represents a list of Player objects.<br><br>
The GamePlayer class (``game_player.gd``) represents a player as part of a game. This player can be either human or AI. It may control a country, or it may be a spectator. The GamePlayers class (``game_players.gd``) represents a list of GamePlayer objects.<br><br>
The Country class (``country.gd``) represents a game's political entity, so not necessarily a "country", but anything that may control some land on the world map. More than one player can control a country at the same time, or, there can also be no player controlling it.<br>
<br>
## Rules
The game's rules are stored and accessed from the GameRules class (``game_rules.gd``). You must assign a GameRules instance to any newly created game. Once the rules are set, they are NOT meant to be changed during the game.
### AI type
- Type 0: dummy AI that does nothing
- Type 1: "TestAI1" evenly spreads its armies around; always attacks
- Type 2: "TestAI2" sends more armies to more important areas; only attacks when it thinks it will win

The default AI type in save files is always 0, regardless of the chosen value for the "Default AI type" rule. What that rule does is give AI players the chosen value at the start of the game.
### AI personality type
The AI personality type defines how the AI makes decisions diplomatically. It's independent from the main AI responsible for actions on the world map. The AI personality always runs its actions before the main AI.

In save files, the default AI personality type is the value chosen for the "Default AI personality type" rule.
<br><br>
## Saving and loading
The only supported save format is currently JSON. Saving as binary is planned and desired, and there are already a few (unused) classes made for binary save/load, but it's not ready yet.<br>
There are many classes dedicated to saving and loading, particularly, ``game_load.gd`` and ``game_save.gd``. Most if not all objects in the code have separate classes for converting from and to raw data.<br>
<br>
## Maps
The game has 3 built-in maps. Internally, these are stored as JSON files, like any other save file. The first two are test maps. The third one is special: it is hard coded to generate new worlds using the provided settings. Currently, users cannot use this feature for their own maps.
<br><br>
If you want to make your own map: information about a map is stored in a dictionary with the key "meta". So for example:
```json
{
    "meta": {
        "name": "My custom map",
        "icon": "./icon.png"
    }
}
```

## Networking
Objects that require synchronization between server and clients do it all manually in their code. These objects must always have the same node path in the scene tree, otherwise synchronization will fail. Yes, this means that anything that needs to be synchronized needs to extend the Node class and be added to the scene tree.<br>
<br>
## Actions
Each thing a player can do when interacting with the game world is represented by its own Action object (``action.gd``). When a player, for example, moves an army, a new ActionArmyMovement is created, applied to the game, and possibly also sent to other players if playing online. This is great because when playing in online multiplayer, you don't need to synchronize the entire game state when someone does something: you just need to send them the action data.<br>
<br>
