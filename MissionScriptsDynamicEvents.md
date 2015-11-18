#####Events

Events are written in a form **procedure EVENT_NAME(EVENT_PARAMETERS);** like so:

    procedure OnHouseBuilt(aHouseID: Integer);
    begin
      //code
    end;

| Ver<br>sion | Event | Description | Parameters and types |
| ------- | ----- | ----------- | -------------------- |
| 6570 | `OnBeacon` | Occurs when a player places a beacon on the map. | `aPlayerIndex: Integer; //Player who placed it` <br> `aX: Integer; //X coordinate of the beacon` <br> `aY: Integer; //Y coordinate of the beacon` |
| 6114 | `OnHouseAfterDestroyed` | Occurs after a house is destroyed and has been completely removed from the game, meaning the area it previously occupied can be used. If you need more information about the house use the !OnHouseDestroyed event. | `aHouseType: Integer; //Type of the house` <br> `aOwner: Integer; //Index of player who owned it` <br> `aX: Integer; //X coordinate of the house` <br> `aY: Integer; //Y coordinate of the house` | 
| 5057 | `OnHouseBuilt` | Occurs when player has built a house | `aHouseID: Integer; //HouseID of the house that was built` |
| 5882 | `OnHouseDamaged` | Occurs when a house is damaged by the enemy soldier. If !AttackerIndex is -1 the house was damaged some other way, such as from Actions.!HouseAddDamage. | `aHouseID: Integer; //House that is damaged` <br> `aAttackerIndex: Integer; //UnitID of attacker` |
| 5407 | `OnHouseDestroyed` | Occurs when a house is destroyed. If !DestroyerIndex is -1 the house was destroyed some other way, such as from Actions.!HouseDestroy. If !DestroyerIndex is the same as the house owner (States.!HouseOwner), the house was demolished by the player who owns it. Otherwise it was destroyed by an enemy. Called just before the house is destroyed so HouseID is usable only during this event, and the area occupied by the house is still unusable. | `aHouseID: Integer; //HouseID of the house that was destroyed` <br> `aDestroyerIndex: Integer; //Index of player who destroyed it` |
| 5871 | `OnHousePlanPlaced` | Occurs when player has placed a house plan | `aPlayerIndex: Integer; //Player who placed it` <br> `X: Integer; //X coordinate of the plan` <br> `Y: Integer; //Y coordinate of the plan` <br> `aHouseType: Integer; //Type of house of the plan` |
| 6298 | `OnHousePlanRemoved` | Occurs when player has removed a house plan | `aPlayerIndex: Integer; //Player who removed it` <br> `X: Integer; //X coordinate of the plan` <br> `Y: Integer; //Y coordinate of the plan` <br> `aHouseType: Integer; //Type of house of the plan` |
| 6220 | `OnGroupHungry` | Occurs when the player would be shown a message about a group being hungry (when they first get hungry, then every 4 minutes after that if there are still hungry group members). Occurs regardless of whether the group has hunger messages enabled or not | `aGroupID: Integer` |
| 6216 | `OnMarketTrade` | Occurs when a trade happens in a market (at the moment when resources are exchanged by serfs). | `aHouseID: Integer; //HouseID of market` <br> `aFromWare: Integer; //From resource in the trade` <br> `aToWare: Integer; //To resource in the trade` |
| 5057 | `OnMissionStart` | Occurs immediately after the mission is loaded |   |
| 5964 | `OnPlanRoadPlaced` | Occurs when a player places a road plan | `aIndex: Integer; //Index of the player` <br> `X: Integer; //X coordinate of the plan` <br> `Y: Integer; //Y coordinate of the plan` |
| 6301 | `OnPlanRoadRemoved` | Occurs when a player removes a road plan | `aIndex: Integer; //Index of the player` <br> `X: Integer; //X coordinate of the plan` <br> `Y: Integer; //Y coordinate of the plan` |
| 5964 | `OnPlanFieldPlaced` | Occurs when a player places a field plan | `aIndex: Integer; //Index of the player` <br> `X: Integer; //X coordinate of the plan` <br> `Y: Integer; //Y coordinate of the plan` |
| 6301 | `OnPlanFieldRemoved` | Occurs when a player removes a field plan | `aIndex: Integer; //Index of the player` <br> `X: Integer; //X coordinate of the plan` <br> `Y: Integer; //Y coordinate of the plan` |
| 5964 | `OnPlanWinefieldPlaced` | Occurs when a player places a winefield plan | `aIndex: Integer; //Index of the player` <br> `X: Integer; //X coordinate of the plan` <br> `Y: Integer; //Y coordinate of the plan` |
| 6301 | `OnPlanWinefieldRemoved` | Occurs when a player removes a winefield plan | `aIndex: Integer; //Index of the player` <br> `X: Integer; //X coordinate of the plan` <br> `Y: Integer; //Y coordinate of the plan` |
| 5057 | `OnPlayerDefeated` | Occurs when certain player has been defeated. Defeat conditions are checked separately by Player AI | `aIndex: Integer; //Index of defeated player` |
| 5057 | `OnPlayerVictory` | Occurs when certain player is declared victorious. Victory conditions are checked separately by Player AI | `aIndex: Integer; //Index of victorious player` |
| 5057 | `OnTick` | Occurs every game logic update |   |
| 6114 | `OnUnitAfterDied` | Occurs after a unit has died and has been completely removed from the game, meaning the tile it previously occupied can be used. If you need more information about the unit use the !OnUnitDied event. Note: Because units have a death animation there is a delay of several ticks between !OnUnitDied and !OnUnitAfterDied. | `aUnitType: Integer; //Type of the unit` <br> `aOwner: Integer; //Index of player who owned it` <br> `aX: Integer; //X coordinate of the unit` <br> `aY: Integer; //Y coordinate of the unit` |
| 6587 | `OnUnitAttacked` | Happens when a unit is attacked (shot at by archers or hit in melee). Attacker is always a warrior (could be archer or melee). This event will occur very frequently during battles. | `aUnitID: Integer; //UnitID who was attacked` <br> `AttackerID: Integer; //Warrior who attacked the unit` |
| 5407 | `OnUnitDied` | Occurs when a unit dies. If !KillerIndex is -1 the unit died from another cause such as hunger or Actions.!UnitKill. Called just before the unit is killed so UnitID is usable only during this event, and the tile occupied by the unit is still taken. | `aUnitID: Integer; //UnitID of the unit that was killed` <br> `aKillerIndex: Integer; //Index of player who killed it` |
| 5057 | `OnUnitTrained` | Occurs when player trains a unit | `aUnitID: Integer; //UnitID of the unit that was trained` |
| 5884 | `OnUnitWounded` | Happens when unit is wounded. Attacker can be a warrior, recruit in tower or unknown (-1) | `aUnitID: Integer; //UnitID who was wounded` <br> `AttackerID: Integer; //Unit who attacked the unit` |
| 5057 | `OnWarriorEquipped` | Occurs when player equips a warrior | `aUnitID: Integer; //UnitID of the warrior that was equipped` <br> `aGroupID: Integer; //GroupID of the warrior that was equipped` |