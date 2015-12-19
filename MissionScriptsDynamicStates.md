####States
All states parameters are numeric and get mapped to unit/house types according to default tables used in DAT scripts.

States are queried in a form **States.STATE_NAME(STATE_PARAMETERS)** like so:
```pascal
    if States.PlayerCount > 5 then
      A := States.UnitCount(1);
```

| Ver<br>sion | State | Description | Query parameters | Type of return value |
| ------- | ----- | ---------------- | ---------------- | -------------------- |
| - | `FindUnitInZone` |   |   |
| 6216 | `ClosestGroup` | Returns the group of the specified player and group type that is closest to the specified coordinates, or -1 if no such group was found. If the group type is -1 any group type will be accepted | 1 - player index <br> 2 - X <br> 3 - Y <br> 4 - Group type | Integer |
| 6216 | `ClosestHouse` | Returns the house of the specified player and house type that is closest to the specified coordinates, or -1 if no such house was found. If the house type is -1 any house type will be accepted |1 - player index <br> 2 - X <br> 3 - Y <br> 4 - House type | Integer |
| 6216 | `ClosestUnit` | Returns the unit of the specified player and unit type that is closest to the specified coordinates, or -1 if no such unit was found. If the unit type is -1 any unit type will be accepted |1 - player index <br> 2 - X <br> 3 - Y <br> 4 - Unit type | Integer |
| 6216 | `ClosestGroupMultipleTypes` | Returns the group of the specified player and group types that is closest to the specified coordinates, or -1 if no such group was found. The group types is a "set of Byte", for example [1,3] |1 - player index <br> 2 - X <br> 3 - Y <br> 4 - Group types | Integer |
| 6216 | `ClosestHouseMultipleTypes` | Returns the house of the specified player and house types that is closest to the specified coordinates, or -1 if no such house was found. The house types is a "set of Byte", for example [11,13,21] |1 - player index <br> 2 - X <br> 3 - Y <br> 4 - House types | Integer |
| 6216 | `ClosestUnitMultipleTypes` | Returns the unit of the specified player and unit types that is closest to the specified coordinates, or -1 if no such unit was found. The unit types is a "set of Byte", for example [0,9] |1 - player index <br> 2 - X <br> 3 - Y <br> 4 - Unit types | Integer |
| 6602 | `ConnectedByRoad` | Check if two tiles are connected by walkable road |1 - X1 <br> 2 - Y1 <br> 3 - X2 <br> 4 - Y2 | Boolean |
| 6602 | `ConnectedByWalking` | Check if two tiles are connected by a walkable route |1 - X1 <br> 2 - Y1 <br> 3 - X2 <br> 4 - Y2 | Boolean |
| 5097 | `FogRevealed` | Check if a tile is revealed in fog of war for a player |1 - player index <br> 2 - X <br> 3 - Y | Boolean |
| 5057 | `GameTime` | Get the number of game ticks since mission start | - | Integer |
| 5057 | `GroupAt` | Returns the ID of the group of the unit on the specified tile or -1 if no group exists there | 1 - X coordinate <br> 2 - Y coordinate | Integer |
| 5272 | `GroupColumnCount` | Returns the number of columns (units per row) of the specified group | 1 - Group ID | Integer |
| 5057 | `GroupDead` | Returns true if the group is dead (all members dead or joined other groups) | 1 - Group ID | Boolean |
| 6523 | `GroupIdle` | Returns true if specified group is idle (has no orders/action) | 1 - Group ID  | Boolean |
| 5057 | `GroupMember` | Returns the unit ID of the specified group member. Member 0 will be the flag holder, 1...!GroupMemberCount-1 will be the other members (0 <= !MemberIndex <= !GroupMemberCount-1) | 1 - Group ID <br> 2 - Member index | Integer |
| 5057 | `GroupMemberCount` | Returns the total number of members of the specified group | 1 - Group ID | Integer |
| 5057 | `GroupOwner` | Returns the owner of the specified group or -1 if Group ID invalid | 1 - Group ID | Integer |
| 5932 | `GroupType` | Returns the type of the specified group or -1 if Group ID invalid | 1 - Group ID | Integer |
| 5057 | `HouseAt` | Returns the ID of the house at the specified location or -1 if no house exists there | 1 - X coordinate <br> 2 - Y coordinate | Integer |
| 6516 | `HouseBarracksRallyPointX` | Returns X coordinate of Rally Point of specified barracks or 0 if BarracksID is invalid | 1 - Barracks ID | Integer |
| 6516 | `HouseBarracksRallyPointY` | Returns Y coordinate of Rally Point of specified barracks or 0 if BarracksID is invalid | 1 - Barracks ID | Integer |
| 6285 | `HouseBuildingProgress` | Returns building progress of the specified house | 1 - House ID | Integer |
| 5993 | `HouseCanReachResources` | Returns true if the specified house can reach the resources that it mines (coal, stone, fish, etc.) | 1 - House ID | Boolean |
| 5057 | `HouseDamage` | Returns the damage of the specified house or -1 if House ID invalid | 1 - House ID | Integer |
| 5057 | `HouseDeliveryBlocked` | Returns true if the specified house has delivery disabled | 1 - House ID | Boolean |
| 5057 | `HouseDestroyed` | Returns true if the house is destroyed | 1 - House ID | Boolean |
| 5057 | `HouseHasOccupant` | Returns true if the specified house currently has an occupant | 1 - House ID | Boolean |
| 5345 | `HouseIsComplete` | Returns true if the specified house is fully built | 1 - House ID | Boolean |
| 6284 | `HouseTypeMaxHealth` | Returns max health of the specified house type | 1 - House type | Integer |
| 5345 | `HouseTypeToOccupantType` | Returns the type of unit that should occupy the specified type of house, or -1 if no unit should occupy it. | 1 - House ID | Integer |
| 5057 | `HouseOwner` | Returns the owner of the specified house or -1 if House ID invalid | 1 - House ID | Integer |
| 5057 | `HousePositionX` | Returns the X coordinate of the specified house or -1 if House ID invalid | 1 - House ID | Integer |
| 5057 | `HousePositionY` | Returns the Y coordinate of the specified house or -1 if House ID invalid | 1 - House ID | Integer |
| 5057 | `HouseRepair` | Returns true if the specified house has repair enabled | 1 - House ID | Boolean |
| 5057 | `HouseResourceAmount` | Returns the amount of the specified resource in the specified house | 1 - House ID <br> 2 - Resource type | Integer |
| 5165 | `HouseSchoolQueue` | Returns the unit type in the specified slot of the school queue. Slot 0 is the unit currently training, slots 1..5 are the queue. | 1 - House ID <br> 2 - slot | Integer |
| 6510 | `HouseSiteIsDigged` | Returns true if specified WIP house area is digged | 1 - House ID | Boolean |
| 5057 | `HouseType` | Returns the type of the specified house | 1 - House ID | Integer |
| 6001 | `HouseTypeName` | Returns the the translated name of the specified house type. Note: To ensure multiplayer consistency the name is returned as a number encoded within a markup which is decoded on output, not the actual translated text. Therefore string operations like !LowerCase will not work. | 1 - House type | !AnsiString |
| 6220 | `HouseUnlocked` | Returns true if the specified player can build the specified house type (unlocked and allowed). | 1 - Player index <br> 2 - House type | Boolean |
| 5099 | `HouseWareBlocked` | Returns true if the specified ware in the specified storehouse or barracks is blocked | 1 - House ID <br> 2 - ware type | Boolean |
| 5165 | `HouseWeaponsOrdered` | Returns the number of the specified weapon ordered to be produced in the specified house | 1 - House ID <br> 2 - ware type | Integer |
| 5099 | `HouseWoodcutterChopOnly` | Returns true if the specified woodcutter's hut is on chop-only mode | 1 - House ID | Boolean |
| 5345 | `IsFieldAt` | Returns true if the specified player has a corn field at the specified location. If player index is -1 it will return true if any player has a corn field at the specified tile | 1 - player index <br> 2 - X <br> 3 - Y | Boolean |
| 5345 | `IsWinefieldAt` | Returns true if the specified player has a winefield at the specified location. If player index is -1 it will return true if any player has a winefield at the specified tile | 1 - player index <br> 2 - X <br> 3 - Y | Boolean |
| 5345 | `IsRoadAt` | Returns true if the specified player has a road at the specified location. If player index is -1 it will return true if any player has a road at the specified tile | 1 - player index <br> 2 - X <br> 3 - Y | Boolean |
| 5057 | `KaMRandom` | Returns a random single (float) such that: 0 <= Number < 1.0 |  | Single |
| 5057 | `KaMRandomI` | Returns a random integer such that: 0 <= Number < !LimitPlusOne | 1 - !LimitPlusOne | Integer |
| 6611 | `LocationCount` | Returns the number of player locations available on the map (including AIs), regardless of whether the location was taken in multiplayer (use !PlayerEnabled to check if a location is being used) |  | Integer |
| 6587 | `MapTileHeight` | Returns the height of the terrain at the top left corner (vertex) of the tile at the specified XY coordinates. Return value range is 0..100 | 1 - X <br> 2 - Y | Integer |
| 6587 | `MapTileObject` | Returns the terrain object ID on the tile at the specified XY coordinates. Object IDs can be seen in the map editor on the objects tab. Object 61 is "block walking". Return value range is 0..255. If there is no object on the tile, the result will be 255. | 1 - X <br> 2 - Y | Integer |
| 6587 | `MapTileRotation` | Returns the rotation of the tile at the specified XY coordinates. Return value range is 0..3 | 1 - X <br> 2 - Y | Integer |
| 6587 | `MapTileType` | Returns the tile type ID of the tile at the specified XY coordinates. Tile IDs can be seen by hovering over the tiles on the terrain tiles tab in the map editor. Return value range is 0..255 | 1 - X <br> 2 - Y | Integer |
| 6613 | `MapWidth` | Returns the width of the map |  | Integer |
| 6613 | `MapHeight` | Returns the height of the map |  | Integer |
| 6287 | `MarketFromWare` | Returns type of !FromWare in specified market, or -1 if no ware is selected | 1 - Market ID | Integer |
| 6217 | `MarketLossFactor` | Returns the factor of resources lost during market trading, used to calculate the !TradeRatio (see explanation in `MarketValue`). This value is constant within one KaM Remake release, but may change in future KaM Remake releases |  | Single |
| 6287 | `MarketOrderAmount` | Returns trade order amount in specified market | 1 - Market ID | Integer |
| 6287 | `MarketToWare` | Returns type of !ToWare in specified market, or -1 if no ware is selected | 1 - Market ID | Integer |
| 6216 | `MarketValue` | Returns the relative market value of the specified resource type, which is a rough indication of the cost to produce that resource. These values are constant within one KaM Remake release, but may change in future KaM Remake releases. The !TradeRatio is calculated as: `MarketLossFactor * MarketValue(To) / (MarketValue(From)`. If the !TradeRatio is >= 1, then the number of _From_ resources required to receive 1 _To_ resource is: `Round(TradeRatio)`. If the trade ratio is < 1 then the number of _To_ resources received for trading 1 _From_ resource is: `Round(1 / TradeRatio)` | 1 - Resource type | Single |
| 5057 | `PeaceTime` | Length of peacetime in ticks (multiplayer) | - | Integer |
| 5057 | `PlayerAllianceCheck` | Check how player 1 feels towards player 2 (order matters). Returns true for ally, false for enemy |1 - player index <br> 2 - player index | Boolean |
| 4758 | `PlayerColorText` | Get players color as text in hex format | 1 - player index | !AnsiString |
| 5057 | `PlayerDefeated` | See if player was defeated | 1 - player index | Boolean |
| 5057 | `PlayerEnabled` | Will be false if nobody selected that location in multiplayer | 1 - player index | Boolean |
| 5165 | `PlayerGetAllUnits` | Returns an array with IDs for all the units of the specified player | 1 - player index | array of Integer |
| 5209 | `PlayerGetAllHouses` | Returns an array with IDs for all the houses of the specified player | 1 - player index | array of Integer |
| 5209 | `PlayerGetAllGroups` | Returns an array with IDs for all the groups of the specified player | 1 - player index | array of Integer |
| 5927 | `PlayerIsAI` | Wherever player is controlled by AI | 1 - player index | !Boolean |
| 5057 | `PlayerName` | Get name of player as a string (for multiplayer) | 1 - player index | !AnsiString |
| 4545 | `PlayerVictorious` | See if player is victorious | 1 - player index | Boolean |
| 5345 | `PlayerWareDistribution` | Returns the ware distribution for the specified resource, house and player | 1 - player index <br> 2 - Resource type <br> 3 - House type | Integer |
| 6323 | `StatAIDefencePositionsCount` | How many defence positions AI player has. Useful for scripts like "if not enough positions and too much groups then add a new position" | 1 - player index | Integer |
| 5057 | `StatArmyCount` | How many military units player has | 1 - player index | Integer |
| 5057 | `StatCitizenCount` | How many citizen player has | 1 - player index | Integer |
| 6328 | `StatHouseMultipleTypesCount` | Returns number of specified house types for specified player. Types is a set of byte, f.e. [11, 13, 21] | 1 - player index  <br> 2 - Types - Set of byte | Integer |
| 5057 | `StatHouseTypeCount` | Specified house type count | 1 - player index  <br> 2 - house type | Integer |
| 6313 | `StatHouseTypePlansCount` | Specified house type plans count | 1 - player index  <br> 2 - house type | Integer |
| 5057 | `StatPlayerCount` | How many active players there are | - | Integer |
| 5057 | `StatResourceProducedCount` | Returns the number of the specified resource produced by the specified player | 1 - Player index <br> 2 - Resource type | Integer |
| 6331 | `StatResourceProducedMultipletypesCount` | Returns the number of the specified resource types produced by the specified player. Types is a set of byte, f.e. [8, 10, 13, 27] for food | 1 - Player index <br> 2 - Resource types - set of byte | Integer |
| 4289 | `StatUnitCount` | Returns the number of units of the specified player | 1 - Player index | Integer |
| 5057 | `StatUnitKilledCount` | Returns the number of the specified unit killed by the specified player | 1 - Player index <br> 2 - Unit type | Integer |
| 6331 | `StatUnitKilledMultipleTypesCount` | Returns the number of the specified unit types killed by the specified player. Types is a set of byte, f.e. [0, 5, 13] | 1 - Player index <br> 2 - Unit types - set of byte | Integer |
| 5057 | `StatUnitLostCount` | Returns the number of the specified unit lost by the specified player | 1 - Player index <br> 2 - Unit type | Integer |
| 6331 | `StatUnitLostMultipleTypesCount` | Returns the number of the specified unit types lost by the specified player. Types is a set of byte, f.e. [0, 5, 13] | 1 - Player index <br> 2 - Unit types - set of byte | Integer |
| 6328 | `StatUnitMultipleTypesCount` | Returns number of specified unit types for specified player. Types is a set of byte, f.e. [0, 5, 13] | 1 - player index  <br> 2 - Types - Set of byte | Integer |
| 5057 | `StatUnitTypeCount` | Specified unit type count | 1 - player index  <br> 2 - unit type | Integer |
| 5057 | `UnitAt` | Returns the ID of the unit on the specified tile or -1 if no unit exists there | 1 - X coordinate <br> 2 - Y coordinate | Integer |
| 5057 | `UnitCarrying` | Returns the ware a serf is carrying, or -1 if the unit is not a serf or is not carrying anything | 1 - Unit ID | Integer |
| 5057 | `UnitDead` | Returns true if the unit is dead | 1 - Unit ID | Boolean |
| 5165 | `UnitDirection` | Returns the direction the specified unit is facing | 1 - Unit ID | Integer |
| 5997 | `UnitHome` | Returns the ID of the house which is the home of the specified unit or -1 if the unit does not have a home | 1 - Unit ID | Integer |
| 5057 | `UnitHunger` | Returns the hunger level of the specified unit as number of ticks until death or -1 if Unit ID invalid | 1 - Unit ID | Integer |
| 6523 | `UnitIdle` | Returns true if specified unit is idle (has no orders/action) | 1 - Unit ID  | Boolean |
| 5057 | `UnitLowHunger` | Gives the hunger level when a unit will try to eat in ticks until death |  | Integer |
| 5057 | `UnitMaxHunger` | Gives the maximum hunger level a unit can have in ticks until death |  | Integer |
| 5057 | `UnitOwner` | Returns the owner of the specified unit or -1 if Unit ID invalid | 1 - Unit ID | Integer |
| 5057 | `UnitPositionX` | Returns the X coordinate of the specified unit or -1 if Unit ID invalid | 1 - Unit ID | Integer |
| 5057 | `UnitPositionY` | Returns the Y coordinate of the specified unit or -1 if Unit ID invalid | 1 - Unit ID | Integer |
| 5057 | `UnitsGroup` | Returns the group that the specified unit (warrior) belongs to or -1 if it does not belong to a group | 1 - Unit ID | Integer |
| 5057 | `UnitType` | Returns the type of the specified unit | 1 - Unit ID | Integer |
| 6001 | `UnitTypeName` | Returns the the translated name of the specified unit type. Note: To ensure multiplayer consistency the name is returned as a number encoded within a markup which is decoded on output, not the actual translated text. Therefore string operations like !LowerCase will not work. | 1 - Unit type | !AnsiString |
| 6001 | `WareTypeName` | Returns the the translated name of the specified ware type. Note: To ensure multiplayer consistency the name is returned as a number encoded within a markup which is decoded on output, not the actual translated text. Therefore string operations like !LowerCase will not work. | 1 - Ware type | !AnsiString |