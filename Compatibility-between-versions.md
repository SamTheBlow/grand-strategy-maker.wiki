This page is for documenting what is and isn't compatible between different versions of the game.

Note that versions 1 and 2 did not have any way to interact, so they are excluded.

## 3 -> 4.0
- ❌ Save files are not compatible.

## 4.0 -> 4.1 -> 4.2
- ✅ Save files are compatible in both directions.
- ❌ Online play is not compatible.

## 4 -> 5.0
- ❌ Save files are not compatible.
- ❌ Online play is not compatible.

### Full list of changes
- Textures are now referred to using an id instead of a file path. This only affects the project icon metadata.
- v5 got rid of the GameRules system. Most game rules were turned into game components.
- 4.0: province data must have a "owner_country_id" number.
> v5 may save province data without one.
- 4.0: province data must have a "buildings" array.
> v5 may save province data without one.
- 4.0: province data may have a "position" vector, which serves as an offset to the province's position.
> v5 no longer supports this.
- 4.0: building data is expected to have "type": "fortress".
> v5 instead expects "type": 0.
- 4.0: fortress position is always a hard-coded offset from the army position, it cannot be changed.
> v5 may save a fortress position independently from the army position. Default fortress position is now (0,0).
- 4.0: turn order is determined by the order of the players in the save data. The currently playing player is saved as a player index
> v5 iterates over countries instead of players. Now saves the playing country's ID, not an index.
- 4.0: random world generation can only occur on a save file named "Random Grid World".
> v5 allows any save file to use random world generation.
- 4.0: random world generation settings are stored inside the metadata. Keys for individual settings are in UPPER_CASE. Does not allow missing values.
> v5 stores them inside the "components" key, as the object with id 0. Keys for individual settings are in snake_case. Allows missing values and uses default values.
- 4.0: save files never have game generation tools run on them.
> v5 allows different generation tools to be used on individual projects. They are stored in the "components" key, each with their own unique id. They only ever run once: the first time the game leaves setup phase.
- 4.0: GamePlayer data uses the "is_human" property along with the "username" property to automatically assign players.
> v5 instead uses a new key "users" in the JSON root that maps player usernames to a GamePlayer id.
- 4.1: in save files, the default value for AI personality is the one defined in the game rules.
> v5 defaults to 0.
- 4.1: diplomacy action data saves a list of already performed actions on that turn.
> v5 instead saves for each action the turn it was last performed.
- 4.2: diplomacy action data must have a "turn_it_became_available" number.
> v5 may save and load data without one.