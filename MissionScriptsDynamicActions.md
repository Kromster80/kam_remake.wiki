####Actions
All action parameters are numeric and get mapped to unit/house types according to default tables used in DAT scripts.

Actions are placed in a form **Actions.ACT_NAME(ACT_PARAMETERS);** like so:
```pascal
    if States.GameTime = 300 then
      Actions.PlayerDefeat(0); //Defeat 1st player
```

| Vers<br>ion | Action | Description | Parameters (Integer) | Return value () |
| ------- | ------ | ----------- | -------------------- | --------------- |
| 6251 | `AIAutoAttackRange` | Sets AI auto attack range. AI groups will automatically attack if you are closer than this many tiles. | 1 - player index <br> 2 - range (1 to 20) |
| 5924 | `AIAutoBuild` | Sets whether the AI should build and manage his own village | 1 - player index <br> 2 - Enabled: Boolean |
| 5924 | `AIAutoDefence` | Sets whether the AI should position his soldiers automatically | 1 - player index <br> 2 - Enabled: Boolean |
| 5932 | `AIAutoRepair` | Sets whether the AI should automatically repair damaged buildings | 1 - player index <br> 2 - Enabled: Boolean |
| 5932 | `AIDefencePositionAdd` | Adds a defence position for the specified AI player | 1 - player index <br> 2 - X <br> 3 - Y <br> 4 - Direction <br> 5 - Group type <br> 6 - Radius <br> 7 - Defence type |  |
| 6309 | `AIDefencePositionRemove` | Removes defence position at X, Y| 1 - player index <br> 2 - X <br> 3 - Y <br> |
| 6323 | `AIDefencePositionRemoveAll` | Removes all defence positions for specified AI player | 1 - player index |
| 6251 | `AIDefendAllies` | Sets whether AI should defend units and houses of allies as if they were its own | 1 - player index <br> 2 - Defend: Boolean |
| 5778 | `AIEquipRate` | Sets the warriors equip rate for AI. (type: 0 - leather, 1 - iron) | 1 - player index <br> 2 - type <br> 3 - rate |
| 5778 | `AIGroupsFormationSet` | Sets the formation the AI uses for defence positions | 1 - player index <br> 2 - Group type <br> 3 - Units <br> 4 - Columns |
| 5932 | `AISoldiersLimit` | Sets the maximum number of soldiers the AI will train, or -1 for unlimited | 1 - player index <br> 2 - count |
| 5924 | `AIRecruitDelay` | Sets the number of ticks before the specified AI will start training recruits | 1 - player index <br> 2 - delay in ticks |
| 5345 | `AIRecruitLimit` | Sets the number of recruits the AI will keep in each barracks | 1 - player index <br> 2 - recruit limit |
| 5924 | `AISerfsPerHouse` | Sets the number of serfs the AI will train per house. Can be a decimal (0.25 for 1 serf per 4 houses) | 1 - player index <br> 2 - value (float) |
| 6251 | `AIStartPosition` | Sets the AI start position which is used for targeting AI attacks | 1 - player index <br> 2 - X <br> 3 - Y |
| 5924 | `AIWorkerLimit` | Sets the maximum number of laborers the AI will train | 1 - player index <br> 2 - count |
| 5938 | `CinematicStart` | Puts the player in cinematic mode, blocking user input and allowing the screen to be panned | 1 - player index |
| 5938 | `CinematicEnd` | Exits cinematic mode | 1 - player index |
| 5938 | `CinematicPanTo` | Pans the center of the player's screen to the given location over a set number of ticks. If Duration = 0 then the screen moves instantly. | 1 - player index <br> 2 - X <br> 3 - Y <br> 4 - Duration |
| 5097 | `FogCoverAll` | Covers (un-reveals) the entire map in fog of war for player | 1 - player index |
| 5097 | `FogCoverCircle` | Covers (un-reveals) a circle in fog of war for player | 1 - player index <br> 2 - location X <br> 3 - location Y <br> 4 - radius |
| 5777 | `FogCoverRect` | Covers a rectangular area in fog of war for player | 1 - player index <br> 2 - from X <br> 3 - from Y <br> 4 - to X <br> 5 - to Y |
| 5097 | `FogRevealAll` | Reveals the entire map in fog of war for player | 1 - player index |
| 5097 | `FogRevealCircle` | Reveals a circle in fog of war for player | 1 - player index <br> 2 - location X <br> 3 - location Y <br> 4 - radius |
| 5777 | `FogRevealRect` | Reveals a rectangular area in fog of war for player | 1 - player index <br> 2 - from X <br> 3 - from Y <br> 4 - to X <br> 5 - to Y |
| 5057 | `GiveAnimal` | Adds an animal to the game and returns the unit ID or -1 if the animal was not able to be added | 1 - Animal type <br> 2 - location X <br> 3 - location Y | UnitID: Integer |
| 6311 | `GiveField` | Adds finished field and returns true if field was successfully added | 1 - Player ID <br> 2 - X <br> 3 - Y | Success: Boolean |
| 5057 | `GiveGroup` | Give player group of warriors and return the group ID or -1 if the group was not able to be added | 1 - player index <br> 2 - Unit type <br> 3 - location X <br> 4 - location Y <br> 5 - face direction <br> 6 - unit count <br> 7 - units per row | GroupID: Integer |
| 5097 | `GiveHouse` | Give player a built house and returns the house ID or -1 if the house was not able to be added | 1 - player index <br> 2 - House type <br> 3 - location X <br> 4 - location Y | HouseID: Integer |
| 6288 | `GiveHouseSite` | Give player a digged house area and returns House ID or -1 if house site was not able to be added. If !AddMaterials = True, wood and stone will be added | 1 - player index <br> 2 - House type <br> 3 - location X <br> 4 - location Y<br> 5 - !AddMaterials: Boolean | HouseID: Integer |
| 6311 | `GiveRoad` | Adds finished road and returns true if road was successfully added | 1 - Player ID <br> 2 - X <br> 3 - Y | Success: Boolean |
| 5057 | `GiveUnit` | Give player a single citizen and returns the unit ID or -1 if the unit was not able to be added | 1 - player index <br> 2 - Unit type <br> 3 - location X <br> 4 - location Y <br> 5 - face direction | UnitID: Integer |
| 5057 | `GiveWares` | Adds amount of wares to players 1st Store | 1 - player index <br> 2 - ware type <br> 3 - count |
| 5165 | `GiveWeapons` | Adds amount of weapons to players 1st Barracks | 1 - player index <br> 2 - ware type <br> 3 - count |
| 6311 | `GiveWineField` | Adds finished winefield and returns true if winefield was successfully added | 1 - Player ID <br> 2 - X <br> 3 - Y | Success: Boolean |
| 6277 | `GroupBlockOrders` | Disables (Disable = True) or enables (Disable = False) control over specifed warriors group | 1 - Group ID <br> 2 - Disable: Boolean |
| 5993 | `GroupDisableHungryMessage` | Sets whether the specified group will alert the player when they become hungry (true to disable hunger messages, false to enable them) | 1 - Group ID <br> 2 - Disabled: Boolean |
| 5993 | `GroupHungerSet` | Set hunger level for all group members | 1 - Group ID <br> 2 - Hunger level (ticks until death) |
| 5993 | `GroupKillAll` | Kills all members of the specified group | 1 - Group ID <br> 2 - Silent: Boolean |
| 5057 | `GroupOrderAttackHouse` | Order the specified group to attack the specified house | 1 - Group ID <br> 2 - House ID |
| 5057 | `GroupOrderAttackUnit` | Order the specified group to attack the specified unit | 1 - Group ID <br> 2 - Unit ID |
| 5057 | `GroupOrderFood` | Order the specified group to request food | 1 - Group ID |
| 5057 | `GroupOrderHalt` | Order the specified group to halt | 1 - Group ID |
| 5057 | `GroupOrderLink` | Order the first specified group to link to the second specified group | 1 - Group ID <br> 2 - Group ID |
| 5057 | `GroupOrderSplit` | Order the specified group to split in half and return the newly create group ID or -1 if splitting failed (e.g. only 1 member) | 1 - Group ID | NewGroupID: Integer |
| 6338 | `GroupOrderSplitUnit` | Splits specified unit from the group  and returns the newly create group ID or -1 if splitting failed (e.g. only 1 member) | 1 - Group ID<br> 2 - Unit ID| NewGroupID: Integer |
| 5057 | `GroupOrderStorm` | Order the specified group to storm attack | 1 - Group ID |
| 5057 | `GroupOrderWalk` | Order the specified group to walk somewhere | 1 - Group ID <br> 2 - X <br> 3 - Y <br> 4 - Direction |
| 5057 | `GroupSetFormation` | Sets the number of columns (units per row) for the specified group | 1 - Group ID <br> 2 - Columns |
| 6510 | `HouseAddBuildingMaterials` | Add building materials to the specified WIP house area | 1 - House ID |
| 6297 | `HouseAddBuildingProgress` | Add 5 points of building progress to the specified WIP house area | 1 - House ID |
| 5057 | `HouseAddDamage` | Add damage to the specified house | 1 - House ID <br> 2 - Damage amount |
| 5441 | `HouseAddRepair` | Reduces damage to the specified house | 1 - House ID <br> 2 - Repair amount |
| 5057 | `HouseAddWaresTo` | Add wares to the specified house | 1 - House ID <br> 2 - ware type <br> 3 - count |
| 5057 | `HouseAllow` | Sets whether the player is allowed to build the specified house. Note: The house must still be unlocked normally (e.g. sawmill for farm), use !HouseUnlock to override that. | 1 - player index <br> 2 - House type <br> 3 - Allowed: Boolean |
| 5174 | `HouseBarracksEquip` | Equips the specified unit from the specified barracks. Returns the number of units successfully equipped. | 1 - House ID <br> 2 - Unit type <br> 3 - Count | Succeeded: Integer |
| 6125 | `HouseBarracksGiveRecruit` | Adds a recruit inside the specified barracks | 1 - House ID |
| 5057 | `HouseDeliveryBlock` | Sets delivery blocking for the specified house | 1 - House ID <br> 2 - Blocked: Boolean |
| 5263 | `HouseDestroy` | Destroys the specified house. Silent means the house will not leave rubble or play destroy sound | 1 - House ID <br> 2 - Silent |
| 5345 | `HouseDisableUnoccupiedMessage` | Sets whether the specified house displays unoccupied messages to the player | 1 - House ID <br> 2 - Disabled: Boolean |
| - | `HouseOwnerSet` | Take house from one player and give it to another |
| 5057 | `HouseRepairEnable` | Enables house repair for the specified house | 1 - House ID <br> 2 - !EnableRepair: Boolean |
| 5174 | `HouseSchoolQueueAdd` | Adds the specified unit to the specified school's queue. Returns the number of units successfully added to the queue. | 1 - House ID <br> 2 - Unit type <br> 3 - Count | Succeeded: Integer |
| 5174 | `HouseSchoolQueueRemove` | Removes the unit from the specified slot of the school queue. Slot 0 is the unit currently training, slots 1..5 are the queue. | 1 - House ID <br> 2 - slot |
| 6015 | `HouseTakeWaresFrom` | Remove wares from the specified house. If a serf was on the way to pick up the ware, the serf will abandon his task | 1 - House ID <br> 2 - ware type <br> 3 - count |
| 5057 | `HouseUnlock` | Allows player to build the specified house even if they don't have the house built that normally unlocks it (e.g. sawmill for farm). Note: Does not override blocked houses, use !HouseAllow for that. | 1 - player index <br> 2 - House type |
| 5099 | `HouseWareBlock` | Blocks a specific ware in a storehouse or barracks | 1 - House ID <br> 2 - ware type <br> 3 - Blocked: Boolean |
| 5099 | `HouseWoodcutterChopOnly` | Sets whether a woodcutter's hut is on chop-only mode | 1 - House ID <br> 2 - !ChopOnly: Boolean |
| 5165 | `HouseWeaponsOrderSet` | Sets the amount of the specified weapon ordered to be produced in the specified house | 1 - House ID <br> 2 - ware type <br> 3 - amount |
| 6067 | `Log` | Writes a line of text to the game log file. Useful for debugging. Note that many calls to this procedure will have a noticeable performance impact, as well as creating a large log file, so it is recommended you don't use it outside of debugging | 1 - Text: !AnsiString |
| 6587 | `MapTileHeightSet` | Sets the height of the terrain at the top left corner (vertex) of the tile at the specified XY coordinates. Returns true if the change succeeded or false if it failed. The change will fail if it would cause a unit to become stuck or a house to be damaged | 1 - X <br> 2 - Y <br> 3 - height (0..100) | Boolean |
| 6587 | `MapTileObjectSet` | Sets the terrain object on the tile at the specified XY coordinates. Object IDs can be seen in the map editor on the objects tab. Object 61 is "block walking". To set no object, use object type 255. Returns true if the change succeeded or false if it failed. The change will fail if it would cause a unit to become stuck or a house/field to be damaged | 1 - X <br> 2 - Y <br> 3 - object type (0..255) | Boolean |
| 6587 | `MapTileSet` | Sets the tile type and rotation at the specified XY coordinates. Tile IDs can be seen by hovering over the tiles on the terrain tiles tab in the map editor. Returns true if the change succeeded or false if it failed. The change will fail if it would cause a unit to become stuck or a house/field to be damaged | 1 - X <br> 2 - Y <br> 3 - tile type (0..255) <br> 4 - tile rotation (0..3) | Boolean |
| 6216 | `MarketSetTrade` | Sets the trade in the specified market | 1 - House ID <br> 2 - from ware type <br> 3 - to ware type <br> 4 - amount |
| 5333 | `OverlayTextSet` | Sets text overlaid on top left of screen. If the player index is -1 it will be set for all players. | 1 - player index <br> 2 - text (!AnsiString) |
| 5333 | `OverlayTextSetFormatted` | Sets text overlaid on top left of screen with formatted arguments (same as [Format](http://www.delphibasics.co.uk/RTL.asp?Name=Format) function). If the player index is -1 it will be set for all players. | 1 - player index <br> 2 - text (!AnsiString) <br> 3 - Array of arguments |
| 5333 | `OverlayTextAppend` | Appends to text overlaid on top left of screen. If the player index is -1 it will be appended for all players. | 1 - player index <br> 2 - text (!AnsiString) |
| 5333 | `OverlayTextAppendFormatted` | Appends to text overlaid on top left of screen with formatted arguments (same as [Format](http://www.delphibasics.co.uk/RTL.asp?Name=Format) function). If the player index is -1 it will be appended for all players. | 1 - player index <br> 2 - text (!AnsiString) <br> 3 - Array of arguments |
| 5057 | `PlanAddField` | Adds a corn field plan. Returns true if the plan was successfully added or false if it failed (e.g. tile blocked) | 1 - Player index <br> 2 - X <br> 3 - Y | Success: Boolean |
| 5057 | `PlanAddHouse` | Adds a house plan. Returns true if the plan was successfully added or false if it failed (e.g. location blocked) | 1 - Player index <br> 2 - House type <br> 3 - X <br> 4 - Y | Success: Boolean |
| 5057 | `PlanAddRoad` | Adds a road plan. Returns true if the plan was successfully added or false if it failed (e.g. tile blocked) | 1 - Player index <br> 2 - X <br> 3 - Y | Success: Boolean |
| 5057 | `PlanAddWinefield` | Adds a wine field plan. Returns true if the plan was successfully added or false if it failed (e.g. tile blocked) | 1 - Player index <br> 2 - X <br> 3 - Y | Success: Boolean |
| 6303 | `PlanConnectRoad` | Connects road plans between two points like AI builder and returns True if road plan was successfully added. If CompletedRoad = True, road will be added instead of plans | 1 - Player index <br> 2 - X1 <br> 3 - Y1<br> 4 - X2<br> 5 - Y2<br> 6 - Completed road - Boolean | Success: Boolean |
| 5345 | `PlanRemove` | Removes house, road or field plans from the specified tile for the specified player | 1 - player index <br> 2 - X <br> 3 - Y | Success: Boolean |
| 5165 | `PlayerAddDefaultGoals` | Add default goals/lost goals for the specified player. If the parameter buildings is true the goals will be important buildings. Otherwise it will be troops. | 1 - player index <br> 2 - buildings: Boolean |
| 5097 | `PlayerAllianceChange` | Change whether player1 is allied to player2. If Compliment is true, then it is set both ways (so also whether player2 is allied to player1) | 1 - player1 index <br> 2 - player2 index <br> 3 - Compliment: Boolean <br> 4 - Allied: Boolean |
| 5057 | `PlayerDefeat` | Proclaims player defeated | 1 - player index |
| 5345 | `PlayerShareFog` | Sets whether player A shares his vision with player B. Sharing can still only happen between allied players, but this command lets you disable allies from sharing. | 1 - player A <br> 2 - player B <br> 3 - Share: Boolean |
| 5345 | `PlayerWareDistribution` | Sets ware distribution for the specified resource, house and player. | 1 - player index <br> 2 - resource type <br> 3 - house type <br> 4 - distribution amount (0..5) |
| 5057 | `PlayerWin` | Set specified player(s) victorious, and all team members of those player(s) if the 2nd parameter !TeamVictory is set to true. All players who were not set to victorious are set to defeated. | 1 - array of player index <br> 2 - !TeamVictory: Boolean |
| 5309 | `PlayWAV` | Plays audio file. If the player index is -1 the sound will be played to all players. Mono or stereo WAV files are supported. WAV file goes in mission folder named: Mission Name.filename.wav | 1 - player index <br> 2 - filename <br> 3 - Volume (0.0 to 1.0) |
| 6220 | `PlayWAVFadeMusic` | Same as `PlayWAV` except music will fade then mute while the WAV is playing, then fade back in afterwards. You should leave a small gap at the start of your WAV file to give the music time to fade | 1 - player index <br> 2 - filename <br> 3 - Volume (0.0 to 1.0) |
| 5309 | `PlayWAVAtLocation` | Plays audio file at a location on the map. If the player index is -1 the sound will be played to all players. Radius specifies approximately the distance at which the sound can no longer be heard (normal game sounds use radius 32). Only mono WAV files are supported. WAV file goes in mission folder named: Mission Name.filename.wav. Will not play if the location is not revealed to the player. Higher volume range is allowed than `PlayWAV` as positional sounds are quieter | 1 - player index <br> 2 - filename <br> 3 - Volume (0.0 to 4.0) <br> 4 - Radius (minimum 28) <br> 5 - X <br> 6 - Y |
| 6222 | `PlayWAVLooped` | Plays looped audio file. If the player index is -1 the sound will be played to all players. Mono or stereo WAV files are supported. WAV file goes in mission folder named: Mission Name.filename.wav. The sound will continue to loop if the game is paused and will restart automatically when the game is loaded. Returns the !LoopIndex of the sound which can be used to stop it with `Actions.StopLoopedWAV` | 1 - player index <br> 2 - filename <br> 3 - Volume (0.0 to 1.0) | !LoopIndex: Integer |
| 6222 | `PlayWAVAtLocationLooped` | Plays looped audio file at a location on the map. If the player index is -1 the sound will be played to all players. Radius specifies approximately the distance at which the sound can no longer be heard (normal game sounds use radius 32). Only mono WAV files are supported. WAV file goes in mission folder named: Mission Name.filename.wav. Will not play if the location is not revealed to the player (will start playing automatically when it is revealed). Higher volume range is allowed than `PlayWAV` as positional sounds are quieter. The sound will continue to loop if the game is paused and will restart automatically when the game is loaded. Returns the !LoopIndex of the sound which can be used to stop it with `Actions.StopLoopedWAV` | 1 - player index <br> 2 - filename <br> 3 - Volume (0.0 to 4.0) <br> 4 - Radius (minimum 28) <br> 5 - X <br> 6 - Y | !LoopIndex: Integer |
| 5927 | `RemoveRoad` | Removes road | 1 - X <br> 2 - Y |
| 5057 | `SetTradeAllowed` | Sets whether the player is allowed to trade the specified resource. | 1 - player index <br> 2 - ware type <br> 3 - Allowed: Boolean |
| 5057 | `ShowMsg` | Displays a message to a player. If the player index is -1 the message will be shown to all players. | 1 - player index <br> 2 - text (!AnsiString) |
| 5345 | `ShowMsgGoto` | Displays a message to a player with a goto button that takes the player to the specified location. If the player index is -1 the message will be shown to all players. | 1 - player index <br> 2 - X <br> 3 - Y <br> 4 - text (!AnsiString) |
| 5333 | `ShowMsgFormatted` | Displays a message to a player with formatted arguments (same as [Format](http://www.delphibasics.co.uk/RTL.asp?Name=Format) function). If the player index is -1 the message will be shown to all players. | 1 - player index <br> 2 - text (!AnsiString) <br> 3 - Array of arguments |
| 5345 | `ShowMsgGotoFormatted` | Displays a message to a player with formatted arguments (same as [Format](http://www.delphibasics.co.uk/RTL.asp?Name=Format) function) and a goto button that takes the player to the specified location. If the player index is -1 the message will be shown to all players. | 1 - player index <br> 2 - X <br> 3 - Y <br> 4 - text (!AnsiString) <br> 5 - Array of arguments |
| 6222 | `StopLoopedWAV` | Stops playing a looped sound that was previously started with either `Actions.PlayWAVLooped` or `Actions.PlayWAVAtLocationLooped`. !LoopIndex is the value that was returned by either of those functions when the looped sound was started. | 1 - !LoopIndex |
| 5993 | `UnitBlock` | Sets whether the specified player can train/equip the specified unit type | 1 - player index <br> 2 - Unit type <br> 3 - Block: Boolean |
| 5057 | `UnitDirectionSet` | Makes the specified unit face a certain direction. Note: Only works on idle units so as not to interfere with game logic and cause crashes. Returns true on success or false on failure. | 1 - Unit ID <br> 2 - Direction | Success: Boolean |
| 5057 | `UnitHungerSet` | Sets the hunger level of the specified unit in ticks until death | 1 - Unit ID <br> 2 - Hunger level (ticks until death) |
| 5099 | `UnitKill` | Kills the specified unit. Silent means the death animation (ghost) and sound won't play | 1 - Unit ID <br> 2 - Silent: Boolean |
| - | `UnitLock` | Lock out the unit from game updates and make it manually scriptable (?) |
| 5057 | `UnitOrderWalk` | Order the specified unit to walk somewhere. Note: Only works on idle units so as not to interfere with game logic and cause crashes. Returns true on success or false on failure. | 1 - Unit ID <br> 2 - X <br> 3 - Y | Success: Boolean |
| - | `UnitOwnerSet` | Take unit from one player and give it to another |
| - | `UnitPositionSet` | Magically move unit from one place to another (?) |