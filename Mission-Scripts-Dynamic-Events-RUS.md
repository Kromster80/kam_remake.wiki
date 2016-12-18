#### События
##### Внимание. Ковычки писать не нужно!
В Pascal События имеют такой вид: "procedure Имя_События(Параметры_События);"
Например вот такой код будет для события "Когда дом построен":
```pascal
    procedure OnHouseBuilt(aHouseID: Integer);
    begin
      //Здесь пишется код
    end;
```
| Версия<br>KAM Remake | Описания события | Параметры и типы |
| ------- | --------------- | -------------------- |
| 6570 | OnBeacon<br><sub> Происходит когда игрок помещает маячок на карту</sub> | <sub>aPlayer: Integer;//aPlayer - переменная индекса игрока который поместил маяк<br> aX: Word; //aX - переменная x маяка <br> aY: Word;//aY - переменная y маяка</sub> |
| 6220 | OnGroupHungry<br><sub> Происходит когда игрок получает сообщении о голодной армии.</sub> | <sub>aGroup: Integer;//aGroup - ИД армии которые голодны</sub> |
| 6114 | OnHouseAfterDestroyed<br><sub> Происходит когда дом не только разрушен но и полностью удален. Тоесть место которое занимал этот дом теперь свободно и может быть использована. Если вам не нужна дополнительная информация то рекомендую использовать событие OnHouseDestroyed</sub> | <sub>aHouseType: THouseType;//aHouseType - тип разрушенного дома <br> aOwner: Integer;//aOwner - Владелец дома <br> aX: Word;//aX - X разрушенного дома <br> aY: Word;//aY - Y разрушенного дома</sub> |
| 5057 | OnHouseBuilt<br><sub> Происходит когда игрок построил дом.</sub> | <sub>aHouse: Integer;//aHouse - ИД построенного дома</sub> |
| 5882 | OnHouseDamaged<br><sub> Происходит при повреждении дома. Если aHouse = -1 то дом поврежден от другой причины например действием HouseAddDamage.</sub> | <sub>aHouse: Integer;//aHouse - ИД поврежденного дома <br> aAttacker: Integer;//aAttacker - Индекс игрока повредившего дом</sub> |
| 5407 | OnHouseDestroyed<br><sub> Происходит когда дом разрушен но его все еще можно восстановить. Если aDestroyerIndex = -1 то дом был разрушен не игроком а другим действием. Например HouseDestroy. Площядь занимаемая домом все еще не пригодна для строительства.</sub> | <sub>aHouse: Integer;//aHouse - ИД Разрушенного дома. <br> aDestroyerIndex: Integer; //aDestroyerIndex - индекс игрока который его разрушил. </sub> |
| 5871 | OnHousePlanPlaced<br><sub> Происходит когда игрок поставил план дома для строительства.</sub> | <sub>aPlayer: Integer;//aPlayer - Индекс игрока который поставил план дома. <br> aX: Word;//aX - X координата куда его поставили. <br> aY: Word;//aY - Y координата куда его поставили <br> aType: THouseType;//aType - Тип дома.</sub> |
| 6298 | OnHousePlanRemoved<br><sub> Происходит когда игрок удалил план дома с карты.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word; <br> aType: THouseType;</sub> |
| 6216 | OnMarketTrade<br><sub> Occurs when a trade happens in a market (at the moment when resources are exchanged by serfs).</sub> | <sub>aMarket: Integer; <br> aFrom: TWareType; <br> aTo: TWareType;</sub> |
| 5057 | OnMissionStart<br><sub> Происходит сразу после загрузки миссии.</sub> | <sub></sub> |
| 5964 | OnPlanFieldPlaced<br><sub> Происходит когда игрок поставил план поля.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 6301 | OnPlanFieldRemoved<br><sub> Происходит когда игрок удалил план поля.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 5964 | OnPlanRoadPlaced<br><sub> Происходит когда игрок поставил план дорожного поля.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 6301 | OnPlanRoadRemoved<br><sub> Происходит когда игрок удалил план дорожного поля.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 5964 | OnPlanWinefieldPlaced<br><sub> Происходит когда игрок поставил план виноградного поля.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 6301 | OnPlanWinefieldRemoved<br><sub> Происходит когда игрок удалил план виноградного поля.</sub> | <sub>aPlayer: Integer; <br> aX: Word; <br> aY: Word;</sub> |
| 5057 | OnPlayerDefeated<br><sub> Происходит когда определенный игрок потерпел поражение.</sub> | <sub>aPlayer: Integer;</sub> |
| 5057 | OnPlayerVictory<br><sub> Происходит когда определенный игрок победил.</sub> | <sub>aPlayer: Integer;</sub> |
| 5057 | OnTick<br><sub> Происходит каждый тик миссии. Примерно 10 тиков = 1 секунде</sub> | <sub></sub> |
| 6114 | OnUnitAfterDied<br><sub> Происходит после того как определенный юнит умер и был полностью удален из миссии. Если вам не нужна подробная информация об юните то используйте событие OnUnitDied. Примечание: Поскольку юниты имеют анимацию смерти есть задержка в несколько тиков между OnUnitDied и OnUnitAfterDied.</sub> | <sub>aUnitType: TUnitType;//aUnitType - Тип умершего юнита <br> aOwner: Integer;//aOwner - Владелец юнита <br> aX: Word;//aX - X координата где юнит умер <br> aY: Word;//aY - Y координата где юнит умер</sub> |
| 6587 | OnUnitAttacked<br><sub> Происходит когда юнит подвергся атаки со стороны армии.</sub> | <sub>aUnit: Integer;//aUnit - Юнит который подвергся атаки <br> aAttacker: Integer; //aAttacker - Воин который напал на юнита</sub> |
| 5407 | OnUnitDied<br><sub> Происходит когда юнит умирает но анимация смерти еще не прозошла. Если aKillerOwner = -1 то Юнит умер от голода или действия UnitKill</sub> | <sub>aUnit: Integer;//aUnit - ИД убитого Юнита <br> aKillerOwner: Integer; //aKillerOwner - Индекс игрока который убил Юнита </sub> |
| 5057 | OnUnitTrained<br><sub> Происходит когда игрок обучил юнита.</sub> | <sub>aUnit: Integer;//aUnit - ИД Юнита</sub> |
| 5884 | OnUnitWounded<br><sub> Happens when unit is wounded. Attacker can be a warrior, recruit in tower or unknown (-1).</sub> | <sub>aUnit: Integer; <br> aAttacker: Integer; // Unit who attacked the unit</sub> |
| 5057 | OnWarriorEquipped<br><sub> Происходит когда игрок вооружает Рекрута.</sub> | <sub>aUnit: Integer;//aUnit - ИД Юнита <br> aGroup: Integer;//aGroup - ИД армии</sub> |