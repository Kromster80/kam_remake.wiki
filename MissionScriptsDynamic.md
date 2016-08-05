### Advanced mission scripts description (.script)

#### Mission scripts

Missions can be easily extended with custom scripts to add special events to them. Each missions script is located in `\Maps\map_name\map_name.script` file, which can be opened in any plain text editor (e.g. Notepad). Scripts are written in !PascalScript language (syntax is very similar to usual Pascal).

Script has 3 ways of interacting with the game - **Events**, **States** and **Actions**. Events get called by the game when they happen. States are values that can be queried from the game. Actions are way to tell the game what to do. Scripts get verified on mission load and any errors are output in a message to a player.

Script file consists of several parts:
```pascal
//Global constants section,  accessible from any place in the script.
//Useful to make parameters easy to change in one place.
const MY_CONSTANT = 7; //by convention constants are written in upper case
//Global variables section, accessible from any place in the script and stored in game memory
var
	I: Integer; //variable number
	A: array [0..3] of Boolean; //array of 4 booleans accessible as A[0], A[1] etc.

//Event handler, when the event happens ingame this function gets called
procedure OnHouseBuilt(..); //Each event has different input parameters list
var //Local variables, they exist only within this procedure
	L: Integer; //variable number 
begin
	//Event code
	L := 7; //assignment of number to a variable
	Actions.ShowMsg(L,'hello'); //Calling a games action with 2 parameters: L and a string 'hello'
end;

//Event handler for "tick" event, which happens 10 times per second (on each game logic update).
procedure OnTick;
begin
	//Code here
	if States.GameTime = 60 then //Check game time and show a message
		Actions.ShowMsg(0,'<>'); //<> is markup to fetch text ID 3 from LIBX translation file
end;
```
Here is Battle Tutorial script explained:
```pascal
procedure OnPlayerDefeated(aIndex: Integer);
begin
	if aIndex = 2 then Actions.ShowMsg(0, '<>');
	if aIndex = 3 then Actions.ShowMsg(0, '<>');
	if aIndex = 4 then Actions.ShowMsg(0, '<>');
end;

procedure OnTick;
begin
	if States.GameTime = 20 then 
		Actions.ShowMsg(0, '<>');
end;
```
Above line means that when `PlayerDefeated` event comes from the game, we check the index of the player that was defeated (aIndex) and issue a command to show certain message to specified player (0, who is human). Also, each tick we check the games time and on tick 20 (2 seconds from mission starting) we show another message. Message text is retrieved from the mission's .LIBX file using the markup <$123> (fetches text ID 123 from LIBX), meaning it will be in the player's own language if a translation has been made.


####Global campaign data
This feature allows you to store data between missions in a campaign. First, create a file in your campaign folder `campaigndata.script`. In that file you must put the definition of the data you want to store. We recommend using a record so you can easily add more data in the future. Here is an example `campaigndata.script`:

```pascal
record
	Mission1: record
		SoldiersRemaining: Integer;
		TimeOfVictory: Integer;
	end;
	Mission2: record
		Army: array of record
			UnitType, X, Y: Integer;
		end;
		TimeOfVictory: Integer;
	end;
end;
```

The data can then be accessed and modified with the global variable `CampaignData` (the type is TCampaignData), for example: `CampaignData.Mission1.TimeOfVictory`. The data is stored in the user's campaign progress file (Saves\Campaigns.dat).
 * The data will be loaded when a campaign mission is started, and saved whenever the user exits, regardless of whether they won the mission. This allows you to record information about failed attempts. If you only want to record data when the user wins the mission, you should only save data into the global variable `CampaignData` within the event `OnPlayerVictory`.
 * The user may go back and play an earlier mission, so it is advised to separate the data which each mission will modify, as shown in the above example. In other words, don't reuse the same structures in every mission since missions might be played out of order.


####Other resources
 * **Lookup tables** (unit/house/ware types): [MissionScriptsLookups](https://github.com/Kromster80/kam_remake/wiki/MissionScriptsLookups)
 * **Scripting tutorial**: [MissionScriptsDynamicTutorial](https://github.com/Kromster80/kam_remake/wiki/MissionScriptsDynamicTutorial)
 * **Scripting hints**: [MissionScriptsHints](MissionScriptsHints)
 * **Language reference**: [Delphi basics](http://www.delphibasics.co.uk/) (note: our scripts don't have all the features of Delphi, but this is still a useful reference)


#####Events

| Ver<br>sion | Event Description | Parameters<br>and types |
| ------- | --------------- | -------------------- |
| 6570 | OnBeacon<br><sub> Occurs when a player places a beacon on the map.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 6220 | OnGroupHungry<br><sub> Occurs when the player would be shown a message about a group being hungry (when they first get hungry, then every 4 minutes after that if there are still hungry group members). Occurs regardless of whether the group has hunger messages enabled or not.</sub> | <sub>aGroup: Integer;</sub> |
| 6114 | OnHouseAfterDestroyed<br><sub> Occurs after a house is destroyed and has been completely removed from the game, meaning the area it previously occupied can be used. If you need more information about the house use the !OnHouseDestroyed event.</sub> | <sub>aHouseType: THouseType; <br> aOwner: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 5057 | OnHouseBuilt<br><sub> Occurs when player has built a house.</sub> | <sub>aHouse: Integer;</sub> |
| 5882 | OnHouseDamaged<br><sub> Occurs when a house is damaged by the enemy soldier. !Attacker is -1 the house was damaged some other way, such as from Actions.!HouseAddDamage.</sub> | <sub>aHouse: Integer; <br> aAttacker: Integer;</sub> |
| 5407 | OnHouseDestroyed<br><sub> Occurs when a house is destroyed. If !DestroyerIndex is -1 the house was destroyed some other way, such as from Actions.!HouseDestroy. If !DestroyerIndex is the same as the house owner (States.!HouseOwner), the house was demolished by the player who owns it. Otherwise it was destroyed by an enemy. Called just before the house is destroyed so HouseID is usable only during this event, and the area occupied by the house is still unusable.</sub> | <sub>aHouse: Integer; <br> aDestroyerIndex: Integer; // Index of player who destroyed it</sub> |
| 5871 | OnHousePlanPlaced<br><sub> Occurs when player has placed a house plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word; <br> aType: THouseType;</sub> |
| 6298 | OnHousePlanRemoved<br><sub> Occurs when player has removed a house plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word; <br> aType: THouseType;</sub> |
| 6216 | OnMarketTrade<br><sub> Occurs when a trade happens in a market (at the moment when resources are exchanged by serfs).</sub> | <sub>aMarket: Integer; <br> aFrom: TWareType; <br> aTo: TWareType;</sub> |
| 5057 | OnMissionStart<br><sub> Occurs immediately after the mission is loaded.</sub> | <sub></sub> |
| | OnPlanRoadPlaced<br><sub> Occurs when player has placed a road plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| | OnPlanRoadRemoved<br><sub> Occurs when player has removed a road plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| | OnPlanFieldPlaced<br><sub> Occurs when player has placed a field plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| | OnPlanFieldRemoved<br><sub> Occurs when player has removed a field plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| | OnPlanWineFieldPlaced<br><sub> Occurs when player has placed a wine field plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| | OnPlanWineFieldRemoved<br><sub> Occurs when player has removed a wine field plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 5057 | OnPlayerDefeated<br><sub> Occurs when certain player has been defeated. Defeat conditions are checked separately by Player AI.</sub> | <sub>aPlayer: Integer;</sub> |
| 5057 | OnPlayerVictory<br><sub> Occurs when certain player is declared victorious. Victory conditions are checked separately by Player AI.</sub> | <sub>aPlayer: Integer;</sub> |
| 5057 | OnTick<br><sub> Occurs every game logic update.</sub> | <sub></sub> |
| 6114 | OnUnitAfterDied<br><sub> Occurs after a unit has died and has been completely removed from the game, meaning the tile it previously occupied can be used. If you need more information about the unit use the !OnUnitDied event. Note: Because units have a death animation there is a delay of several ticks between !OnUnitDied and !OnUnitAfterDied.</sub> | <sub>aUnitType: TUnitType; <br> aOwner: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 6587 | OnUnitAttacked<br><sub> Happens when a unit is attacked (shot at by archers or hit in melee). Attacker is always a warrior (could be archer or melee). This event will occur very frequently during battles.</sub> | <sub>aUnit: Integer; <br> aAttacker: Integer; // Warrior who attacked the unit</sub> |
| 5407 | OnUnitDied<br><sub> Occurs when a unit dies. If !KillerIndex is -1 the unit died from another cause such as hunger or Actions.!UnitKill. Called just before the unit is killed so UnitID is usable only during this event, and the tile occupied by the unit is still taken.</sub> | <sub>aUnit: Integer; <br> aKillerOwner: Integer; // Index of player who killed it</sub> |
| 5057 | OnUnitTrained<br><sub> Occurs when player trains a unit.</sub> | <sub>aUnit: Integer;</sub> |
| 5884 | OnUnitWounded<br><sub> Happens when unit is wounded. Attacker can be a warrior, recruit in tower or unknown (-1).</sub> | <sub>aUnit: Integer; <br> aAttacker: Integer; // Unit who attacked the unit</sub> |
| 5057 | OnWarriorEquipped<br><sub> Occurs when player equips a warrior.</sub> | <sub>aUnit: Integer; <br> aGroup: Integer;</sub> |

Events are written in a form **procedure EVENT_NAME(EVENT_PARAMETERS);** like so:
```pascal
    procedure OnHouseBuilt(aHouseID: Integer);
    begin
    	//code
    end;
```
####States
All states parameters are numeric and get mapped to unit/house types according to default tables used in DAT scripts.

| Ver<br>sion | State Description | Parameters<br>and types | Returns |
| ------- | --------------- | -------------------- | ------- |
| 6216 | ClosestGroup<br><sub> Returns the group of the specified player and group type that is closest to the specified coordinates, r -1 if no such group was found. If the group type is -1 any group type will be accepted</sub> | <sub>aPlayer: Integer; <br> X: Integer; <br> Y: Integer; <br> aGroupType: Integer;</sub> | <sub>Integer // Group ID</sub> |
| 6216 | ClosestGroupMultipleTypes<br><sub> Returns the group of the specified player and group types that is closest to the specified coordinates, or -1 if no such group was found. The group types is a "set of Byte", for example [1,3]</sub> | <sub>aPlayer: Integer; <br> X: Integer; <br> Y: Integer; <br> aGroupTypes: set of Byte; // Set of group types</sub> | <sub>Integer // Group ID</sub> |
| 6216 | ClosestHouse<br><sub> Returns the house of the specified player and house type that is closest to the specified coordinates, or -1 if no such house was found. If the house type is -1 any house type will be accepted</sub> | <sub>aPlayer: Integer; <br> X: Integer; <br> Y: Integer; <br> aHouseType: Integer;</sub> | <sub>Integer // House ID</sub> |
| 6216 | ClosestHouseMultipleTypes<br><sub> Returns the house of the specified player and house types that is closest to the specified coordinates, or -1 if no such house was found. The house types is a "set of Byte", for example [11,13,21]</sub> | <sub>aPlayer: Integer; <br> X: Integer; <br> Y: Integer; <br> aHouseTypes: set of Byte; // Set of house types</sub> | <sub>Integer // House ID</sub> |
| 6216 | ClosestUnit<br><sub> Returns the unit of the specified player and unit type that is closest to the specified coordinates, or -1 if no such unit was found. If the unit type is -1 any unit type will be accepted</sub> | <sub>aPlayer: Integer; <br> X: Integer; <br> Y: Integer; <br> aUnitType: Integer;</sub> | <sub>Integer // Unit ID</sub> |
| 6216 | ClosestUnitMultipleTypes<br><sub> Returns the unit of the specified player and unit types that is closest to the specified coordinates, or -1 if no such unit was found. The unit types is a "set of Byte", for example [0,9]</sub> | <sub>aPlayer: Integer; <br> X: Integer; <br> Y: Integer; <br> aUnitTypes: set of Byte; // Set of unit types</sub> | <sub>Integer // Unit ID</sub> |
| 6602 | ConnectedByRoad<br><sub> Check if two tiles are connected by walkable road</sub> | <sub>X1: Integer; // left coordinate <br> Y1: Integer; // top coordinate <br> X2: Integer; // right coordinate <br> Y2: Integer; // bottom coordinate</sub> | <sub>Boolean // Connected</sub> |
| 6602 | ConnectedByWalking<br><sub> Check if two tiles are connected by a walkable route</sub> | <sub>X1: Integer; // Left coordinate <br> Y1: Integer; // Top coordinate <br> X2: Integer; // Right coordinate <br> Y2: Integer; // Bottom coordinate</sub> | <sub>Boolean // Connected</sub> |
| 5097 | FogRevealed<br><sub> Check if a tile is revealed in fog of war for a player</sub> | <sub>aPlayer: Byte; <br> aX: Word; <br> aY: Word;</sub> | <sub>Boolean // Revealed</sub> |
| 5057 | GameTime<br><sub> Get the number of game ticks since mission start</sub> | <sub></sub> | <sub>Cardinal // Ticks (~10 per second)</sub> |
| 5057 | GroupAt<br><sub> Returns the ID of the group of the unit on the specified tile or -1 if no group exists there</sub> | <sub>aX: Word; <br> aY: Word;</sub> | <sub>Integer // Group ID</sub> |
| 5272 | GroupColumnCount<br><sub> Returns the number of columns (units per row) of the specified group</sub> | <sub>aGroupID: Integer;</sub> | <sub>Integer // Column count</sub> |
| 5057 | GroupDead<br><sub> Returns true if the group is dead (all members dead or joined other groups)</sub> | <sub>aGroupID: Integer;</sub> | <sub>Boolean // Dead</sub> |
| 6523 | GroupIdle<br><sub> Returns true if specified group is idle (has no orders/action)</sub> | <sub>aGroupID: Integer;</sub> | <sub>Boolean // Idle</sub> |
| 5057 | GroupMember<br><sub> Returns the unit ID of the specified group member. Member 0 will be the flag holder, 1...!GroupMemberCount-1 will be the other members (0 <= !MemberIndex <= !GroupMemberCount-1)</sub> | <sub>aGroupID: Integer; <br> aMemberIndex: Integer;</sub> | <sub>Integer // Unit ID</sub> |
| 5057 | GroupMemberCount<br><sub> Returns the total number of members of the specified group</sub> | <sub>aGroupID: Integer;</sub> | <sub>Integer // Member count</sub> |
| 5057 | GroupOwner<br><sub> Returns the owner of the specified group or -1 if Group ID invalid</sub> | <sub>aGroupID: Integer;</sub> | <sub>Integer // Player ID</sub> |
| 5932 | GroupType<br><sub> Returns the type of the specified group or -1 if Group ID invalid</sub> | <sub>aGroupID: Integer;</sub> | <sub>Integer // Group type</sub> |
| 5057 | HouseAt<br><sub> Returns the ID of the house at the specified location or -1 if no house exists there</sub> | <sub>aX: Word; <br> aY: Word;</sub> | <sub>Integer // House ID</sub> |
| 6516 | HouseBarracksRallyPointX<br><sub> Returns X coordinate of Rally Point of specified barracks or 0 if BarracksID is invalid</sub> | <sub>aBarracks: Integer;</sub> | <sub>Integer // X coordinate</sub> |
| 6516 | HouseBarracksRallyPointY<br><sub> Returns Y coordinate of Rally Point of specified barracks or 0 if BarracksID is invalid</sub> | <sub>aBarracks: Integer;</sub> | <sub>Integer // Y coordinate</sub> |
| 6285 | HouseBuildingProgress<br><sub> Returns building progress of the specified house</sub> | <sub>aHouseID: Integer;</sub> | <sub>Word // Building progress</sub> |
| 5993 | HouseCanReachResources<br><sub> Returns true if the specified house can reach the resources that it mines (coal, stone, fish, etc.)</sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean // Reachable</sub> |
| 5057 | HouseDamage<br><sub> Returns the damage of the specified house or -1 if House ID invalid</sub> | <sub>aHouseID: Integer;</sub> | <sub>Integer // House damage</sub> |
| 5057 | HouseDeliveryBlocked<br><sub> Returns true if the specified house has delivery disabled</sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean // Blocked</sub> |
| 5057 | HouseDestroyed<br><sub> Returns true if the house is destroyed</sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean // Destroyed</sub> |
| 5057 | HouseHasOccupant<br><sub> Returns true if the specified house currently has an occupant</sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean // Has occupant</sub> |
| 5345 | HouseIsComplete<br><sub> Returns true if the specified house is fully built</sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean</sub> |
| 5057 | HouseOwner<br><sub> Returns the owner of the specified house or -1 if House ID invalid</sub> | <sub>aHouseID: Integer;</sub> | <sub>Integer // Player ID</sub> |
| 5057 | HousePositionX<br><sub> Returns the X coordinate of the specified house or -1 if House ID invalid</sub> | <sub>aHouseID: Integer;</sub> | <sub>Integer // X coordinate</sub> |
| 5057 | HousePositionY<br><sub> Returns the Y coordinate of the specified house or -1 if House ID invalid</sub> | <sub>aHouseID: Integer;</sub> | <sub>Integer // Y coordinate</sub> |
| 5057 | HouseRepair<br><sub> Returns true if the specified house has repair enabled</sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean // Repair enabled</sub> |
| 5057 | HouseResourceAmount<br><sub> Returns the amount of the specified resource in the specified house</sub> | <sub>aHouseID: Integer; <br> aResource: Integer;</sub> | <sub>Integer // Number of resources</sub> |
| 5165 | HouseSchoolQueue<br><sub> Returns the unit type in the specified slot of the school queue. Slot 0 is the unit currently training, slots 1..5 are the queue.</sub> | <sub>aHouseID: Integer; <br> QueueIndex: Integer; // Queue index (0..5)</sub> | <sub>Integer // Unit type</sub> |
| 6510 | HouseSiteIsDigged<br><sub> Returns true if specified WIP house area is digged</sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean // Digged</sub> |
| 5057 | HouseType<br><sub> Returns the type of the specified house</sub> | <sub>aHouseID: Integer;</sub> | <sub>Integer // House type</sub> |
| 6284 | HouseTypeMaxHealth<br><sub> Returns max health of the specified house type</sub> | <sub>aHouseType: Integer;</sub> | <sub>Word // Max health</sub> |
| 6001 | HouseTypeName<br><sub> Returns the the translated name of the specified house type. Note: To ensure multiplayer consistency the name is returned as a number encoded within a markup which is decoded on output, not the actual translated text. Therefore string operations like !LowerCase will not work.</sub> | <sub>aHouseType: Byte;</sub> | <sub>AnsiString // House type name</sub> |
| 5345 | HouseTypeToOccupantType<br><sub> Returns the type of unit that should occupy the specified type of house, or -1 if no unit should occupy it.</sub> | <sub>aHouseType: Integer;</sub> | <sub>Integer // Unit type</sub> |
| 6220 | HouseUnlocked<br><sub> Returns true if the specified player can build the specified house type (unlocked and allowed).</sub> | <sub>aPlayer: Word; <br> aHouseType: Word;</sub> | <sub>Boolean // House unlocked</sub> |
| 5099 | HouseWareBlocked<br><sub> Returns true if the specified ware in the specified storehouse or barracks is blocked</sub> | <sub>aHouseID: Integer; <br> aWareType: Integer;</sub> | <sub>Boolean // Ware blocked</sub> |
| 5165 | HouseWeaponsOrdered<br><sub> Returns the number of the specified weapon ordered to be produced in the specified house</sub> | <sub>aHouseID: Integer; <br> aWareType: Integer;</sub> | <sub>Integer // Number of ordered weapons</sub> |
| 5099 | HouseWoodcutterChopOnly<br><sub> Returns true if the specified woodcutter's hut is on chop-only mode</sub> | <sub>aHouseID: Integer;</sub> | <sub>Boolean // Chop-only</sub> |
| 5345 | IsFieldAt<br><sub> Returns true if the specified player has a corn field at the specified location. If player index is -1 it will return true if any player has a corn field at the specified tile</sub> | <sub>aPlayer: Shortint; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean // Is field</sub> |
| 5345 | IsRoadAt<br><sub> Returns true if the specified player has a road at the specified location. If player index is -1 it will return true if any player has a road at the specified tile</sub> | <sub>aPlayer: Shortint; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean // Is road</sub> |
| 5345 | IsWinefieldAt<br><sub> Returns true if the specified player has a winefield at the specified location. If player index is -1 it will return true if any player has a winefield at the specified tile</sub> | <sub>aPlayer: Shortint; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean // Is winefield</sub> |
| 6216 | KaMRandom<br><sub> Returns a random single (float) such that: 0 <= Number < 1.0</sub> | <sub></sub> | <sub>Single // Decimal number 0.0 to 1.0</sub> |
| 6216 | KaMRandomI<br><sub> Returns a random integer such that: 0 <= Number</sub> | <sub>aMax:Integer: ;</sub> | <sub>Integer // Number 0 to aMax</sub> |
| 6611 | LocationCount<br><sub> Returns the number of player locations available on the map (including AIs), regardless of whether the location was taken in multiplayer (use !PlayerEnabled to check if a location is being used)</sub> | <sub></sub> | <sub>Integer // Number of locations</sub> |
| 6613 | MapHeight<br><sub> Returns the height of the map</sub> | <sub></sub> | <sub>Integer // Height</sub> |
| 6587 | MapTileHeight<br><sub> Returns the height of the terrain at the top left corner (vertex) of the tile at the specified XY coordinates.</sub> | <sub>X: Integer; <br> Y: Integer;</sub> | <sub>Integer // Height (0..100)</sub> |
| 6587 | MapTileObject<br><sub> Returns the terrain object ID on the tile at the specified XY coordinates. Object IDs can be seen in the map editor on the objects tab. Object 61 is "block walking". If there is no object on the tile, the result will be 255.</sub> | <sub>X: Integer; <br> Y: Integer;</sub> | <sub>Integer // Object type (0..255)</sub> |
| 6587 | MapTileRotation<br><sub> Returns the rotation of the tile at the specified XY coordinates.</sub> | <sub>X: Integer; <br> Y: Integer;</sub> | <sub>Integer // Rotation (0..3)</sub> |
| 6587 | MapTileType<br><sub> Returns the tile type ID of the tile at the specified XY coordinates. Tile IDs can be seen by hovering over the tiles on the terrain tiles tab in the map editor.</sub> | <sub>X: Integer; <br> Y: Integer;</sub> | <sub>Integer // Tile type (0..255)</sub> |
| 6613 | MapWidth<br><sub> Returns the width of the map</sub> | <sub></sub> | <sub>Integer // Width</sub> |
| 6287 | MarketFromWare<br><sub> Returns type of !FromWare in specified market, or -1 if no ware is selected</sub> | <sub>aMarketID: Integer;</sub> | <sub>Integer // Ware type</sub> |
| 6217 | MarketLossFactor<br><sub> Returns the factor of resources lost during market trading, used to calculate the !TradeRatio (see explanation in MarketValue). This value is constant within one KaM Remake release, but may change in future KaM Remake releases</sub> | <sub></sub> | <sub>Single // Loss factor</sub> |
| 6287 | MarketOrderAmount<br><sub> Returns trade order amount in specified market</sub> | <sub>aMarketID: Integer;</sub> | <sub>Integer // Order amount</sub> |
| 6287 | MarketToWare<br><sub> Returns type of !ToWare in specified market, or -1 if no ware is selected</sub> | <sub>aMarketID: Integer;</sub> | <sub>Integer // Ware type</sub> |
| 6216 | MarketValue<br><sub> Returns the relative market value of the specified resource type, which is a rough indication of the cost to produce that resource. These values are constant within one KaM Remake release, but may change in future KaM Remake releases. The !TradeRatio is calculated as: MarketLossFactor * MarketValue(To) / (MarketValue(From). If the !TradeRatio is >= 1, then the number of From resources required to receive 1 To resource is: Round(TradeRatio). If the trade ratio is < 1 then the number of To resources received for trading 1 From resource is: Round(1 / TradeRatio)</sub> | <sub>aRes: Integer;</sub> | <sub>Single // Value</sub> |
| 5057 | PeaceTime<br><sub> Length of peacetime in ticks (multiplayer)</sub> | <sub></sub> | <sub>Cardinal // Ticks (~10 per second)</sub> |
| 5057 | PlayerAllianceCheck<br><sub> Check how player 1 feels towards player 2 (order matters). Returns true for ally, false for enemy</sub> | <sub>aPlayer1: Byte; <br> aPlayer2: Byte;</sub> | <sub>Boolean // Allied</sub> |
| 4758 | PlayerColorText<br><sub> Get players color as text in hex format</sub> | <sub>aPlayer: Byte;</sub> | <sub>AnsiString // Player color</sub> |
| 5057 | PlayerDefeated<br><sub> See if player was defeated</sub> | <sub>aPlayer: Byte;</sub> | <sub>Boolean // Defeated</sub> |
| 5057 | PlayerEnabled<br><sub> Will be false if nobody selected that location in multiplayer</sub> | <sub>aPlayer: Byte;</sub> | <sub>Boolean // Enabled</sub> |
| 5209 | PlayerGetAllGroups<br><sub> Returns an array with IDs for all the groups of the specified player</sub> | <sub>aPlayer: Byte;</sub> | <sub>array of Integer // Array of group IDs</sub> |
| 5209 | PlayerGetAllHouses<br><sub> Returns an array with IDs for all the houses of the specified player</sub> | <sub>aPlayer: Byte;</sub> | <sub>array of Integer // Array of house IDs</sub> |
| 5165 | PlayerGetAllUnits<br><sub> Returns an array with IDs for all the units of the specified player</sub> | <sub>aPlayer: Byte;</sub> | <sub>array of Integer // Array of unit IDs</sub> |
| 5927 | PlayerIsAI<br><sub> Wherever player is controlled by AI</sub> | <sub>aPlayer: Byte;</sub> | <sub>Boolean // Player is AI</sub> |
| 5057 | PlayerName<br><sub> Get name of player as a string (for multiplayer)</sub> | <sub>aPlayer: Byte;</sub> | <sub>AnsiString // Player name</sub> |
| 4545 | PlayerVictorious<br><sub> See if player is victorious</sub> | <sub>aPlayer: Byte;</sub> | <sub>Boolean // Victorious</sub> |
| 5345 | PlayerWareDistribution<br><sub> Returns the ware distribution for the specified resource, house and player</sub> | <sub>aPlayer: Byte; <br> aWareType: Byte; <br> aHouseType: Byte;</sub> | <sub>Byte // Ware distribution [0..5]</sub> |
| 6323 | StatAIDefencePositionsCount<br><sub> How many defence positions AI player has. Useful for scripts like "if not enough positions and too much groups then add a new position"</sub> | <sub>aPlayer: Byte;</sub> | <sub>Integer // Defence position count</sub> |
| 5057 | StatArmyCount<br><sub> How many military units player has</sub> | <sub>aPlayer: Byte;</sub> | <sub>Integer // Army count</sub> |
| 5057 | StatCitizenCount<br><sub> How many citizen player has</sub> | <sub>aPlayer: Byte;</sub> | <sub>Integer // Citizen count</sub> |
| 6328 | StatHouseMultipleTypesCount<br><sub> Returns number of specified house types for specified player.</sub> | <sub>aPlayer: Byte; <br> aTypes: set of Byte; // House types eg. [11, 13, 21]</sub> | <sub>Integer // Total number of houses</sub> |
| 5057 | StatHouseTypeCount<br><sub> Returns the total number of the specified house type for the specified player.</sub> | <sub>aPlayer: Byte; <br> aHouseType: Byte;</sub> | <sub>Integer // Number of houses</sub> |
| 6313 | StatHouseTypePlansCount<br><sub> Specified house type plans count</sub> | <sub>aPlayer: Byte; <br> aHouseType: Byte;</sub> | <sub>Integer // Number of plans</sub> |
| 5057 | StatPlayerCount<br><sub> How many active players there are.</sub> | <sub></sub> | <sub>Integer // Number of players</sub> |
| 5057 | StatResourceProducedCount<br><sub> Returns the number of the specified resource produced by the specified player</sub> | <sub>aPlayer: Byte; <br> aResType: Byte;</sub> | <sub>Integer // Number of produced resources</sub> |
| 6331 | StatResourceProducedMultipleTypesCount<br><sub> Returns the number of the specified resource types produced by the specified player.</sub> | <sub>aPlayer: Byte; <br> aTypes: set of Byte; // Set of ware types eg. [8, 10, 13, 27] for food</sub> | <sub>Integer // Number of produced resources</sub> |
| 4289 | StatUnitCount<br><sub> Returns the number of units of the specified player</sub> | <sub>aPlayer: Byte;</sub> | <sub>Integer // Number of units</sub> |
| 5057 | StatUnitKilledCount<br><sub> Returns the number of the specified unit killed by the specified player</sub> | <sub>aPlayer: Byte; <br> aUnitType: Byte;</sub> | <sub>Integer // Number of killed units</sub> |
| 6331 | StatUnitKilledMultipleTypesCount<br><sub> Returns the number of the specified unit types killed by the specified player.</sub> | <sub>aPlayer: Byte; <br> aTypes: set of Byte;</sub> | <sub>Integer // Set of unit types eg. [0, 5, 13]</sub> |
| 5057 | StatUnitLostCount<br><sub> Returns the number of the specified unit lost by the specified player</sub> | <sub>aPlayer: Byte; <br> aUnitType: Byte;</sub> | <sub>Integer // Number of lost units</sub> |
| 6331 | StatUnitLostMultipleTypesCount<br><sub> Returns the number of the specified unit types lost by the specified player.</sub> | <sub>aPlayer: Byte; <br> aTypes: set of Byte; // Set of unit types eg. [0, 5, 13]</sub> | <sub>Integer // Number of lost units</sub> |
| 6328 | StatUnitMultipleTypesCount<br><sub> Returns number of specified unit types for specified player.</sub> | <sub>aPlayer: Byte; <br> aTypes: set of Byte; // Set of unit types eg. [0, 5, 13]</sub> | <sub>Integer // Total number of  units</sub> |
| 5057 | StatUnitTypeCount<br><sub> Returns number of specified unit type for specified player</sub> | <sub>aPlayer: Byte; <br> aUnitType: Byte;</sub> | <sub>Integer // Number of units</sub> |
| 5057 | UnitAt<br><sub> Returns the ID of the unit on the specified tile or -1 if no unit exists there</sub> | <sub>aX: Word; <br> aY: Word;</sub> | <sub>Integer // Unit ID</sub> |
| 5057 | UnitCarrying<br><sub> Returns the ware a serf is carrying, or -1 if the unit is not a serf or is not carrying anything</sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer // Ware type</sub> |
| 5057 | UnitDead<br><sub> Returns true if the unit is dead</sub> | <sub>aUnitID: Integer;</sub> | <sub>Boolean // Dead</sub> |
| 5165 | UnitDirection<br><sub> Returns the direction the specified unit is facing</sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer // Direction (0..7)</sub> |
| 5997 | UnitHome<br><sub> Returns the ID of the house which is the home of the specified unit or -1 if the unit does not have a home</sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer // House ID</sub> |
| 5057 | UnitHunger<br><sub> Returns the hunger level of the specified unit as number of ticks until death or -1 if Unit ID invalid</sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer // Hunger</sub> |
| 6523 | UnitIdle<br><sub> Returns true if specified unit is idle (has no orders/action)</sub> | <sub>aUnitID: Integer;</sub> | <sub>Boolean // Idle</sub> |
| 5057 | UnitLowHunger<br><sub> Gives the hunger level when a unit will try to eat in ticks until death</sub> | <sub></sub> | <sub>Integer // Hunger in ticks</sub> |
| 5057 | UnitMaxHunger<br><sub> Gives the maximum hunger level a unit can have in ticks until death</sub> | <sub></sub> | <sub>Integer // Hunger in ticks</sub> |
| 5057 | UnitOwner<br><sub> Returns the owner of the specified unit or -1 if Unit ID invalid</sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer // Player ID</sub> |
| 5057 | UnitPositionX<br><sub> Returns the X coordinate of the specified unit or -1 if Unit ID invalid</sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer // X coordinate</sub> |
| 5057 | UnitPositionY<br><sub> Returns the Y coordinate of the specified unit or -1 if Unit ID invalid</sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer // Y coordinate</sub> |
| 5057 | UnitsGroup<br><sub> Returns the group that the specified unit (warrior) belongs to or -1 if it does not belong to a group</sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer // Group ID</sub> |
| 5057 | UnitType<br><sub> Returns the type of the specified unit</sub> | <sub>aUnitID: Integer;</sub> | <sub>Integer // Unit type</sub> |
| 6001 | UnitTypeName<br><sub> Returns the the translated name of the specified unit type. Note: To ensure multiplayer consistency the name is returned as a number encoded within a markup which is decoded on output, not the actual translated text. Therefore string operations like !LowerCase will not work.</sub> | <sub>aUnitType: Byte;</sub> | <sub>AnsiString // Unit type name</sub> |
| 6001 | WareTypeName<br><sub> Returns the the translated name of the specified ware type. Note: To ensure multiplayer consistency the name is returned as a number encoded within a markup which is decoded on output, not the actual translated text. Therefore string operations like !LowerCase will not work.</sub> | <sub>aWareType: Byte;</sub> | <sub>AnsiString // Ware type name</sub> |

States are queried in a form **States.STATE_NAME(STATE_PARAMETERS)** like so:
```pascal
if States.PlayerCount > 5 then
	A := States.UnitCount(1);
```
####Actions
All action parameters are numeric and get mapped to unit/house types according to default tables used in DAT scripts.

| Ver<br>sion | Action Description | Parameters<br>and types | Returns |
| ------- | --------------- | -------------------- | ------- |
| 6251 | AIAutoAttackRange<br><sub> Sets AI auto attack range. AI groups will automatically attack if you are closer than this many tiles.</sub> | <sub>aPlayer: Byte; <br> aRange: Word; // Range (1 to 20)</sub> | <sub></sub> |
| 5924 | AIAutoBuild<br><sub> Sets whether the AI should build and manage his own village</sub> | <sub>aPlayer: Byte; <br> aAuto: Boolean;</sub> | <sub></sub> |
| 5924 | AIAutoDefence<br><sub> Sets whether the AI should position his soldiers automatically</sub> | <sub>aPlayer: Byte; <br> aAuto: Boolean;</sub> | <sub></sub> |
| 5932 | AIAutoRepair<br><sub> Sets whether the AI should automatically repair damaged buildings</sub> | <sub>aPlayer: Byte; <br> aAuto: Boolean;</sub> | <sub></sub> |
| 5932 | AIDefencePositionAdd<br><sub> Adds a defence position for the specified AI player</sub> | <sub>aPlayer: Byte; <br> X: Integer; <br> Y: Integer; <br> aDir: Byte; <br> aGroupType: Byte; <br> aRadius: Word; <br> aDefType: Byte;</sub> | <sub></sub> |
| 6309 | AIDefencePositionRemove<br><sub> Removes defence position at X, Y</sub> | <sub>aPlayer: Byte; <br> X: Integer; <br> Y: Integer;</sub> | <sub></sub> |
| 6323 | AIDefencePositionRemoveAll<br><sub> Removes all defence positions for specified AI player</sub> | <sub>aPlayer: Byte;</sub> | <sub></sub> |
| 6251 | AIDefendAllies<br><sub> Sets whether AI should defend units and houses of allies as if they were its own</sub> | <sub>aPlayer: Byte; <br> aDefend: Boolean;</sub> | <sub></sub> |
| 5778 | AIEquipRate<br><sub> Sets the warriors equip rate for AI.</sub> | <sub>aPlayer: Byte; <br> aType: Byte; // type: 0 - leather, 1 - iron <br> aRate: Word;</sub> | <sub></sub> |
| 5778 | AIGroupsFormationSet<br><sub> Sets the formation the AI uses for defence positions</sub> | <sub>aPlayer: Byte; <br> aType: Byte; <br> aCount: Word; <br> aColumns: Word;</sub> | <sub></sub> |
| 5924 | AIRecruitDelay<br><sub> Sets the number of ticks before the specified AI will start training recruits</sub> | <sub>aPlayer: Byte; <br> aDelay: Cardinal;</sub> | <sub></sub> |
| 5345 | AIRecruitLimit<br><sub> Sets the number of recruits the AI will keep in each barracks</sub> | <sub>aPlayer: Byte; <br> aLimit: Byte;</sub> | <sub></sub> |
| 5924 | AISerfsPerHouse<br><sub> Sets the number of serfs the AI will train per house. Can be a decimal (0.25 for 1 serf per 4 houses)</sub> | <sub>aPlayer: Byte; <br> aSerfs: Single;</sub> | <sub></sub> |
| 5932 | AISoldiersLimit<br><sub> Sets the maximum number of soldiers the AI will train, or -1 for unlimited</sub> | <sub>aPlayer: Byte; <br> aLimit: Integer;</sub> | <sub></sub> |
| 6251 | AIStartPosition<br><sub> Sets the AI start position which is used for targeting AI attacks</sub> | <sub>aPlayer: Byte; <br> X: Word; <br> Y: Word;</sub> | <sub></sub> |
| 5924 | AIWorkerLimit<br><sub> Sets the maximum number of laborers the AI will train</sub> | <sub>aPlayer: Byte; <br> aLimit: Byte;</sub> | <sub></sub> |
| 5938 | CinematicEnd<br><sub> Exits cinematic mode</sub> | <sub>aPlayer: Byte;</sub> | <sub></sub> |
| 5938 | CinematicPanTo<br><sub> Pans the center of the player's screen to the given location over a set number of ticks. If Duration = 0 then the screen moves instantly.</sub> | <sub>aPlayer: Byte; <br> X: Word; <br> Y: Word; <br> Duration: Word;</sub> | <sub></sub> |
| 5938 | CinematicStart<br><sub> Puts the player in cinematic mode, blocking user input and allowing the screen to be panned</sub> | <sub>aPlayer: Byte;</sub> | <sub></sub> |
| 5097 | FogCoverAll<br><sub> Covers (un-reveals) the entire map in fog of war for player</sub> | <sub>aPlayer: Byte;</sub> | <sub></sub> |
| 5097 | FogCoverCircle<br><sub> Reveals a circle in fog of war for player</sub> | <sub>aPlayer: Word; <br> X: Word; <br> Y: Word; <br> aRadius: Word;</sub> | <sub></sub> |
| 5777 | FogCoverRect<br><sub> Covers a rectangular area in fog of war for player</sub> | <sub>aPlayer: Word; <br> X1: Word; // Left coordinate <br> Y1: Word; // Top coordinate <br> X2: Word; // Right coordinate <br> Y2: Word; // Bottom coordinate</sub> | <sub></sub> |
| 5097 | FogRevealAll<br><sub> Reveals the entire map in fog of war for player</sub> | <sub>aPlayer: Byte;</sub> | <sub></sub> |
| 5097 | FogRevealCircle<br><sub> Reveals a circle in fog of war for player</sub> | <sub>aPlayer: Word; <br> X: Word; <br> Y: Word; <br> aRadius: Word;</sub> | <sub></sub> |
| 5777 | FogRevealRect<br><sub> Reveals a rectangular area in fog of war for player</sub> | <sub>aPlayer: Word; <br> X1: Word; // Left coordinate <br> Y1: Word; // Top coordinate <br> X2: Word; // Right coordinate <br> Y2: Word; // Bottom coordinate</sub> | <sub></sub> |
| 5057 | GiveAnimal<br><sub> Adds an animal to the game and returns the unit ID or -1 if the animal was not able to be added</sub> | <sub>aType: Word; <br> X: Word; <br> Y: Word;</sub> | <sub>Integer</sub> |
| 6311 | GiveField<br><sub> Adds finished field and returns true if field was successfully added</sub> | <sub>aPlayer: Word; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean</sub> |
| 5057 | GiveGroup<br><sub> Give player group of warriors and return the group ID or -1 if the group was not able to be added</sub> | <sub>aPlayer: Word; <br> aType: Word; <br> X,Y: Word; <br> aDir: Word; <br> aCount: Word; <br> aColumns: Word; // Units per row</sub> | <sub>Integer</sub> |
| 5097 | GiveHouse<br><sub> Give player a built house and returns the house ID or -1 if the house was not able to be added</sub> | <sub>aPlayer: Integer; <br> aHouseType: Integer; <br> X,Y: Integer;</sub> | <sub>Integer</sub> |
| 6288 | GiveHouseSite<br><sub> Give player a digged house area and returns House ID or -1 if house site was not able to be added. If !AddMaterials = True, wood and stone will be added</sub> | <sub>aPlayer: Integer; <br> aHouseType: Integer; <br> X: Integer; <br> Y: Integer; <br> aAddMaterials: Boolean;</sub> | <sub>Integer</sub> |
| 6311 | GiveRoad<br><sub> Adds finished road and returns true if road was successfully added</sub> | <sub>aPlayer: Word; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean</sub> |
| 5057 | GiveUnit<br><sub> Give player a single citizen and returns the unit ID or -1 if the unit was not able to be added</sub> | <sub>aPlayer: Word; <br> aType: Word; <br> X: Word; <br> Y: Word; <br> aDir: Word;</sub> | <sub>Integer</sub> |
| 5057 | GiveWares<br><sub> Adds amount of wares to players 1st Store</sub> | <sub>aPlayer: Word; <br> aType: Word; <br> aCount: Word;</sub> | <sub></sub> |
| 5165 | GiveWeapons<br><sub> Adds amount of weapons to players 1st Barracks</sub> | <sub>aPlayer: Word; <br> aType: Word; <br> aCount: Word;</sub> | <sub></sub> |
| 6277 | GroupBlockOrders<br><sub> Disables (Disable = True) or enables (Disable = False) control over specifed warriors group</sub> | <sub>aGroupID: Integer; <br> aBlock: Boolean;</sub> | <sub></sub> |
| 5993 | GroupDisableHungryMessage<br><sub> Sets whether the specified group will alert the player when they become hungry (true to disable hunger messages, false to enable them)</sub> | <sub>aGroupID: Integer; <br> aDisable: Boolean;</sub> | <sub></sub> |
| 5993 | GroupHungerSet<br><sub> Set hunger level for all group members</sub> | <sub>aGroupID: Integer; <br> aHungerLevel: Integer; // Hunger level (ticks until death)</sub> | <sub></sub> |
| 5993 | GroupKillAll<br><sub> Kills all members of the specified group</sub> | <sub>aGroupID: Integer; <br> aSilent: Boolean;</sub> | <sub></sub> |
| 5057 | GroupOrderAttackHouse<br><sub> Order the specified group to attack the specified house</sub> | <sub>aGroupID: Integer; <br> aHouseID: Integer;</sub> | <sub></sub> |
| 5057 | GroupOrderAttackUnit<br><sub> Order the specified group to attack the specified unit</sub> | <sub>aGroupID: Integer; <br> aUnitID: Integer;</sub> | <sub></sub> |
| 5057 | GroupOrderFood<br><sub> Order the specified group to request food</sub> | <sub>aGroupID: Integer;</sub> | <sub></sub> |
| 5057 | GroupOrderHalt<br><sub> Order the specified group to halt</sub> | <sub>aGroupID: Integer;</sub> | <sub></sub> |
| 5057 | GroupOrderLink<br><sub> Order the first specified group to link to the second specified group</sub> | <sub>aGroupID: Integer; <br> aDestGroupID: Integer;</sub> | <sub></sub> |
| 5057 | GroupOrderSplit<br><sub> Order the specified group to split in half. Return the newly create group ID or -1 if splitting failed (e.g. only 1 member)</sub> | <sub>aGroupID: Integer;</sub> | <sub>Integer</sub> |
| 6338 | GroupOrderSplitUnit<br><sub> Splits specified unit from the group. Returns the newly create group ID or -1 if splitting failed (e.g. only 1 member)</sub> | <sub>aGroupID: Integer; <br> aUnitID: Integer;</sub> | <sub>Integer</sub> |
| 5057 | GroupOrderStorm<br><sub> Order the specified group to storm attack</sub> | <sub>aGroupID: Integer;</sub> | <sub></sub> |
| 5057 | GroupOrderWalk<br><sub> Order the specified group to walk somewhere</sub> | <sub>aGroupID: Integer; <br> X: Word; <br> Y: Word; <br> aDirection: Word;</sub> | <sub></sub> |
| 5057 | GroupSetFormation<br><sub> Sets the number of columns (units per row) for the specified group</sub> | <sub>aGroupID: Integer; <br> aNumColumns: Byte;</sub> | <sub></sub> |
| 6510 | HouseAddBuildingMaterials<br><sub> Add building materials to the specified WIP house area</sub> | <sub>aHouseID: Integer;</sub> | <sub></sub> |
| 6297 | HouseAddBuildingProgress<br><sub> Add 5 points of building progress to the specified WIP house area</sub> | <sub>aHouseID: Integer;</sub> | <sub></sub> |
| 5057 | HouseAddDamage<br><sub> Add damage to the specified house</sub> | <sub>aHouseID: Integer; <br> aDamage: Word;</sub> | <sub></sub> |
| 5441 | HouseAddRepair<br><sub> Reduces damage to the specified house</sub> | <sub>aHouseID: Integer; <br> aRepair: Word;</sub> | <sub></sub> |
| 5057 | HouseAddWaresTo<br><sub> Add wares to the specified house</sub> | <sub>aHouseID: Integer; <br> aType: Word; <br> aCount: Word;</sub> | <sub></sub> |
| 5057 | HouseAllow<br><sub> Sets whether the player is allowed to build the specified house. Note: The house must still be unlocked normally (e.g. sawmill for farm), use !HouseUnlock to override that.</sub> | <sub>aPlayer: Word; <br> aHouseType: Word; <br> aAllowed: Boolean;</sub> | <sub></sub> |
| 5174 | HouseBarracksEquip<br><sub> Equips the specified unit from the specified barracks. Returns the number of units successfully equipped.</sub> | <sub>aHouseID: Integer; <br> aUnitType: Integer; <br> aCount: Integer;</sub> | <sub>Integer</sub> |
| 6125 | HouseBarracksGiveRecruit<br><sub> Adds a recruit inside the specified barracks</sub> | <sub>aHouseID: Integer;</sub> | <sub></sub> |
| 5057 | HouseDeliveryBlock<br><sub> Sets delivery blocking for the specified house</sub> | <sub>aHouseID: Integer; <br> aDeliveryBlocked: Boolean;</sub> | <sub></sub> |
| 5263 | HouseDestroy<br><sub> Destroys the specified house. Silent means the house will not leave rubble or play destroy sound</sub> | <sub>aHouseID: Integer; <br> aSilent: Boolean;</sub> | <sub></sub> |
| 5345 | HouseDisableUnoccupiedMessage<br><sub> Sets whether the specified house displays unoccupied messages to the player</sub> | <sub>aHouseID: Integer; <br> aDisabled: Boolean;</sub> | <sub></sub> |
| 5057 | HouseRepairEnable<br><sub> Enables house repair for the specified house</sub> | <sub>aHouseID: Integer; <br> aRepairEnabled: Boolean;</sub> | <sub></sub> |
| 5174 | HouseSchoolQueueAdd<br><sub> Adds the specified unit to the specified school's queue. Returns the number of units successfully added to the queue.</sub> | <sub>aHouseID: Integer; <br> aUnitType: Integer; <br> aCount: Integer;</sub> | <sub>Integer</sub> |
| 5174 | HouseSchoolQueueRemove<br><sub> Removes the unit from the specified slot of the school queue. Slot 0 is the unit currently training, slots 1..5 are the queue.</sub> | <sub>aHouseID: Integer; <br> QueueIndex: Integer;</sub> | <sub></sub> |
| 6015 | HouseTakeWaresFrom<br><sub> Remove wares from the specified house. If a serf was on the way to pick up the ware, the serf will abandon his task</sub> | <sub>aHouseID: Integer; <br> aType: Word; <br> aCount: Word;</sub> | <sub></sub> |
| 5057 | HouseUnlock<br><sub> Allows player to build the specified house even if they don't have the house built that normally unlocks it (e.g. sawmill for farm). Note: Does not override blocked houses, use !HouseAllow for that.</sub> | <sub>aPlayer: Word; <br> aHouseType: Word;</sub> | <sub></sub> |
| 5099 | HouseWareBlock<br><sub> Blocks a specific ware in a storehouse or barracks</sub> | <sub>aHouseID: Integer; <br> aWareType: Integer; <br> aBlocked: Boolean;</sub> | <sub></sub> |
| 5165 | HouseWeaponsOrderSet<br><sub> Sets the amount of the specified weapon ordered to be produced in the specified house</sub> | <sub>aHouseID: Integer; <br> aWareType: Integer; <br> aAmount: Integer;</sub> | <sub></sub> |
| 5099 | HouseWoodcutterChopOnly<br><sub> Sets whether a woodcutter's hut is on chop-only mode</sub> | <sub>aHouseID: Integer; <br> aChopOnly: Boolean;</sub> | <sub></sub> |
| 6067 | Log<br><sub> Writes a line of text to the game log file. Useful for debugging. Note that many calls to this procedure will have a noticeable performance impact, as well as creating a large log file, so it is recommended you don't use it outside of debugging</sub> | <sub>aText: ; <br> AnsiString: ;</sub> | <sub></sub> |
| 6587 | MapTileHeightSet<br><sub> Sets the height of the terrain at the top left corner (vertex) of the tile at the specified XY coordinates. Returns true if the change succeeded or false if it failed. The change will fail if it would cause a unit to become stuck or a house to be damaged</sub> | <sub>X: Integer; <br> Y: Integer; <br> Height: Integer; // Height (0..100)</sub> | <sub>Boolean</sub> |
| 6587 | MapTileObjectSet<br><sub> Sets the terrain object on the tile at the specified XY coordinates. Object IDs can be seen in the map editor on the objects tab. Object 61 is "block walking". To set no object, use object type 255. Returns true if the change succeeded or false if it failed. The change will fail if it would cause a unit to become stuck or a house/field to be damaged</sub> | <sub>X: Integer; <br> Y: Integer; <br> Obj: Integer; // Object type (0..255)</sub> | <sub>Boolean</sub> |
| 6587 | MapTileSet<br><sub> Sets the tile type and rotation at the specified XY coordinates. Tile IDs can be seen by hovering over the tiles on the terrain tiles tab in the map editor. Returns true if the change succeeded or false if it failed. The change will fail if it would cause a unit to become stuck or a house/field to be damaged</sub> | <sub>X: Integer; <br> Y: Integer; <br> aType: Integer; // Tile type (0..255) <br> aRotation: Integer; // Tile rotation (0..3)</sub> | <sub>Boolean</sub> |
| 6216 | MarketSetTrade<br><sub> Sets the trade in the specified market</sub> | <sub>aMarketID: Integer; <br> aFrom: Integer; <br> aTo: Integer; <br> aAmount: Integer;</sub> | <sub></sub> |
| 5333 | OverlayTextAppend<br><sub> Appends to text overlaid on top left of screen. If the player index is -1 it will be appended for all players.</sub> | <sub>aPlayer: Shortint; <br> aText: ; <br> AnsiString: ;</sub> | <sub></sub> |
| 5333 | OverlayTextAppendFormatted<br><sub> Appends to text overlaid on top left of screen with formatted arguments (same as Format function). If the player index is -1 it will be appended for all players.</sub> | <sub>aPlayer: Shortint; <br> aText: array of const; <br> AnsiString: array of const; <br> Params: array of const; // Array of arguments</sub> | <sub></sub> |
| 5333 | OverlayTextSet<br><sub> Sets text overlaid on top left of screen. If the player index is -1 it will be set for all players.</sub> | <sub>aPlayer: Shortint; <br> aText: ; <br> AnsiString: ;</sub> | <sub></sub> |
| 5333 | OverlayTextSetFormatted<br><sub> Sets text overlaid on top left of screen with formatted arguments (same as Format function). If the player index is -1 it will be set for all players.</sub> | <sub>aPlayer: Shortint; <br> aText: array of const; <br> AnsiString: array of const; <br> Params: array of const; // Array of arguments</sub> | <sub></sub> |
| 5057 | PlanAddField<br><sub> Adds a corn field plan. Returns true if the plan was successfully added or false if it failed (e.g. tile blocked)</sub> | <sub>aPlayer: Word; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean</sub> |
| 5057 | PlanAddHouse<br><sub> Adds a road plan. Returns true if the plan was successfully added or false if it failed (e.g. tile blocked)</sub> | <sub>aPlayer: Word; <br> aHouseType: Word; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean</sub> |
| 5057 | PlanAddRoad<br><sub> Adds a road plan. Returns true if the plan was successfully added or false if it failed (e.g. tile blocked)</sub> | <sub>aPlayer: Word; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean</sub> |
| 5057 | PlanAddWinefield<br><sub> Adds a wine field plan. Returns true if the plan was successfully added or false if it failed (e.g. tile blocked)</sub> | <sub>aPlayer: Word; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean</sub> |
| 6303 | PlanConnectRoad<br><sub> Connects road plans between two points like AI builder and returns True if road plan was successfully added. If CompletedRoad = True, road will be added instead of plans</sub> | <sub>aPlayer: Integer; <br> X1: Integer; // Left coordinate <br> Y1: Integer; // Top coordinate <br> X2: Integer; // Right coordinate <br> Y2: Integer; // Bottom coordinate <br> aCompleted: Boolean; // Completed road</sub> | <sub>Boolean</sub> |
| 5345 | PlanRemove<br><sub> Removes house, road or field plans from the specified tile for the specified player Returns true if the plan was successfully removed or false if it failed (e.g. tile blocked)</sub> | <sub>aPlayer: Word; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean</sub> |
| 5165 | PlayerAddDefaultGoals<br><sub> Add default goals/lost goals for the specified player. If the parameter buildings is true the goals will be important buildings. Otherwise it will be troops.</sub> | <sub>aPlayer: Byte; <br> aBuildings: Boolean;</sub> | <sub></sub> |
| 5097 | PlayerAllianceChange<br><sub> Change whether player1 is allied to player2. If Compliment is true, then it is set both ways (so also whether player2 is allied to player1)</sub> | <sub>aPlayer1: Byte; <br> aPlayer2: Byte; <br> aCompliment: Boolean; // Both ways <br> aAllied: Boolean;</sub> | <sub></sub> |
| 5057 | PlayerDefeat<br><sub> Proclaims player defeated</sub> | <sub>aPlayer: Word;</sub> | <sub></sub> |
| 5345 | PlayerShareFog<br><sub> Sets whether player A shares his vision with player B. Sharing can still only happen between allied players, but this command lets you disable allies from sharing.</sub> | <sub>aPlayer1: Word; <br> aPlayer2: Word; <br> aShare: Boolean;</sub> | <sub></sub> |
| 5345 | PlayerWareDistribution<br><sub> Sets ware distribution for the specified resource, house and player.</sub> | <sub>aPlayer: Byte; <br> aWareType: Byte; <br> aHouseType: Byte; <br> aAmount: Byte; // Distribution amount (0..5)</sub> | <sub></sub> |
| 5057 | PlayerWin<br><sub> Set specified player(s) victorious, and all team members of those player(s) if the 2nd parameter !TeamVictory is set to true. All players who were not set to victorious are set to defeated.</sub> | <sub>aVictors: array of Integer; // Array of player IDs <br> aTeamVictory: Boolean;</sub> | <sub></sub> |
| 5309 | PlayWAV<br><sub> Plays audio file. If the player index is -1 the sound will be played to all players. Mono and stereo WAV files are supported. WAV file goes in mission folder named: Mission Name.filename.wav</sub> | <sub>aPlayer: Shortint; <br> aFileName: Single; <br> AnsiString: Single; <br> Volume: Single; // Audio level (0.0 to 1.0)</sub> | <sub></sub> |
| 5309 | PlayWAVAtLocation<br><sub> Plays audio file at a location on the map. If the player index is -1 the sound will be played to all players. Radius specifies approximately the distance at which the sound can no longer be heard (normal game sounds use radius 32). Only mono WAV files are supported. WAV file goes in mission folder named: Mission Name.filename.wav. Will not play if the location is not revealed to the player. Higher volume range is allowed than PlayWAV as positional sounds are quieter</sub> | <sub>aPlayer: Shortint; <br> aFileName: Single; <br> AnsiString: Single; <br> Volume: Single; // Audio level (0.0 to 1.0) <br> Radius: Single; // Radius (minimum 28) <br> X: Word; <br> Y: Word;</sub> | <sub></sub> |
| 6222 | PlayWAVAtLocationLooped<br><sub> Plays looped audio file at a location on the map. If the player index is -1 the sound will be played to all players. Radius specifies approximately the distance at which the sound can no longer be heard (normal game sounds use radius 32). Only mono WAV files are supported. WAV file goes in mission folder named: Mission Name.filename.wav. Will not play if the location is not revealed to the player (will start playing automatically when it is revealed). Higher volume range is allowed than PlayWAV as positional sounds are quieter. The sound will continue to loop if the game is paused and will restart automatically when the game is loaded.</sub> | <sub>aPlayer: Shortint; <br> aFileName: Single; <br> AnsiString: Single; <br> Volume: Single; // Audio level (0.0 to 1.0) <br> Radius: Single; // Radius (minimum 28) <br> X: Word; <br> Y: Word;</sub> | <sub>Integer //LoopIndex of the sound</sub> |
| 6220 | PlayWAVFadeMusic<br><sub> Same as PlayWAV except music will fade then mute while the WAV is playing, then fade back in afterwards. You should leave a small gap at the start of your WAV file to give the music time to fade</sub> | <sub>aPlayer: Shortint; <br> aFileName: Single; <br> AnsiString: Single; <br> Volume: Single; // Audio level (0.0 to 1.0)</sub> | <sub></sub> |
| 6222 | PlayWAVLooped<br><sub> Plays looped audio file. If the player index is -1 the sound will be played to all players. Mono or stereo WAV files are supported. WAV file goes in mission folder named: Mission Name.filename.wav. The sound will continue to loop if the game is paused and will restart automatically when the game is loaded.</sub> | <sub>aPlayer: Shortint; <br> aFileName: Single; <br> AnsiString: Single; <br> Volume: Single; // Audio level (0.0 to 1.0)</sub> | <sub>Integer //LoopIndex of the sound</sub> |
| 5927 | RemoveRoad<br><sub> Removes road</sub> | <sub>X: Word; <br> Y: Word;</sub> | <sub></sub> |
| 5057 | SetTradeAllowed<br><sub> Sets whether the player is allowed to trade the specified resource.</sub> | <sub>aPlayer: Word; <br> aResType: Word; <br> aAllowed: Boolean;</sub> | <sub></sub> |
| 5057 | ShowMsg<br><sub> Displays a message to a player. If the player index is -1 the message will be shown to all players.</sub> | <sub>aPlayer: Shortint; <br> aText: ; <br> AnsiString: ;</sub> | <sub></sub> |
| 5333 | ShowMsgFormatted<br><sub> Displays a message to a player with formatted arguments (same as Format function). If the player index is -1 the message will be shown to all players.</sub> | <sub>aPlayer: Shortint; <br> aText: array of const; <br> AnsiString: array of const; <br> Params: array of const; // Array of arguments</sub> | <sub></sub> |
| 5345 | ShowMsgGoto<br><sub> Displays a message to a player with a goto button that takes the player to the specified location. If the player index is -1 the message will be shown to all players.</sub> | <sub>aPlayer: Shortint; <br> aX: Word; <br> aY: Word; <br> aText: ; <br> AnsiString: ;</sub> | <sub></sub> |
| 5345 | ShowMsgGotoFormatted<br><sub> Displays a message to a player with formatted arguments (same as Format function) and a goto button that takes the player to the specified location. If the player index is -1 the message will be shown to all players.</sub> | <sub>aPlayer: Shortint; <br> aX: Word; <br> aY: Word; <br> aText: array of const; <br> AnsiString: array of const; <br> Params: array of const; // Array of arguments</sub> | <sub></sub> |
| 6222 | StopLoopedWAV<br><sub> Stops playing a looped sound that was previously started with either Actions.PlayWAVLooped or Actions.PlayWAVAtLocationLooped. LoopIndex is the value that was returned by either of those functions when the looped sound was started.</sub> | <sub>aLoopIndex: Integer;</sub> | <sub></sub> |
| 5993 | UnitBlock<br><sub> Sets whether the specified player can train/equip the specified unit type</sub> | <sub>aPlayer: Byte; <br> aType: Word; <br> aBlock: Boolean;</sub> | <sub></sub> |
| 5057 | UnitDirectionSet<br><sub> Makes the specified unit face a certain direction. Note: Only works on idle units so as not to interfere with game logic and cause crashes. Returns true on success or false on failure.</sub> | <sub>aUnitID: Integer; <br> aDirection: Integer;</sub> | <sub>Boolean</sub> |
| 5057 | UnitHungerSet<br><sub> Sets the hunger level of the specified unit in ticks until death</sub> | <sub>aUnitID: Integer; <br> aHungerLevel: Integer; // Hunger level (ticks until death)</sub> | <sub></sub> |
| 5099 | UnitKill<br><sub> Kills the specified unit. Silent means the death animation (ghost) and sound won't play</sub> | <sub>aUnitID: Integer; <br> aSilent: Boolean;</sub> | <sub></sub> |
| 5057 | UnitOrderWalk<br><sub> Order the specified unit to walk somewhere. Note: Only works on idle units so as not to interfere with game logic and cause crashes. Returns true on success or false on failure.</sub> | <sub>aUnitID: Integer; <br> X: Word; <br> Y: Word;</sub> | <sub>Boolean</sub> |

Actions are placed in a form **Actions.ACT_NAME(ACT_PARAMETERS);** like so:
```pascal
if States.GameTime = 300 then
	Actions.PlayerDefeat(0); //Defeat 1st player
```