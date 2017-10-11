#### Events

Events are written in a form **procedure EVENT_NAME(EVENT_PARAMETERS);** like so:
```pascal
    procedure OnHouseBuilt(aHouseID: Integer);
    begin
      // code
    end;
```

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
| 5964 | OnPlanFieldPlaced<br><sub> Occurs when player has placed a field plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 6301 | OnPlanFieldRemoved<br><sub> Occurs when player has removed a field plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 5964 | OnPlanRoadPlaced<br><sub> Occurs when player has placed a road plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 6301 | OnPlanRoadRemoved<br><sub> Occurs when player has removed a road plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 5964 | OnPlanWinefieldPlaced<br><sub> Occurs when player has placed a wine field plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 6301 | OnPlanWinefieldRemoved<br><sub> Occurs when player has removed a wine field plan.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 5057 | OnPlayerDefeated<br><sub> Occurs when certain player has been defeated. Defeat conditions are checked separately by Player AI.</sub> | <sub>aPlayer: Integer;</sub> |
| 5057 | OnPlayerVictory<br><sub> Occurs when certain player is declared victorious. Victory conditions are checked separately by Player AI.</sub> | <sub>aPlayer: Integer;</sub> |
| 5057 | OnTick<br><sub> Occurs every game logic update.</sub> | <sub></sub> |
| 6114 | OnUnitAfterDied<br><sub> Occurs after a unit has died and has been completely removed from the game, meaning the tile it previously occupied can be used. If you need more information about the unit use the !OnUnitDied event. Note: Because units have a death animation there is a delay of several ticks between !OnUnitDied and !OnUnitAfterDied.</sub> | <sub>aUnitType: TUnitType; <br> aOwner: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 6587 | OnUnitAttacked<br><sub> Happens when a unit is attacked (shot at by archers or hit in melee). Attacker is always a warrior (could be archer or melee). This event will occur very frequently during battles.</sub> | <sub>aUnit: Integer; <br> aAttacker: Integer; // Warrior who attacked the unit</sub> |
| 5407 | OnUnitDied<br><sub> Occurs when a unit dies. If !KillerIndex is -1 the unit died from another cause such as hunger or Actions.!UnitKill. Called just before the unit is killed so UnitID is usable only during this event, and the tile occupied by the unit is still taken.</sub> | <sub>aUnit: Integer; <br> aKillerOwner: Integer; // Index of player who killed it</sub> |
| 5057 | OnUnitTrained<br><sub> Occurs when player trains a unit.</sub> | <sub>aUnit: Integer;</sub> |
| 5884 | OnUnitWounded<br><sub> Happens when unit is wounded. Attacker can be a warrior, recruit in tower or unknown (-1).</sub> | <sub>aUnit: Integer; <br> aAttacker: Integer; // Unit who attacked the unit</sub> |
| 5057 | OnWarriorEquipped<br><sub> Occurs when player equips a warrior.</sub> | <sub>aUnit: Integer; <br> aGroup: Integer;</sub> |
