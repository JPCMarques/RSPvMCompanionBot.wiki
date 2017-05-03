Subclass of [Monster][MonsterLink]

## Additional attributes:

| Variable   | Type   | Function                                   |
|:----------:|:------:|:------------------------------------------:|
| slayerExp  | float  | Slayer exp given by killing the monster.   |
| slayerLvl  | int    | Slayer level required to kill the monster. |
| assignedBy | [ICollection][ICollectionLink]<[SlayerMaster][SMLink]> | List of slayer masters that assign this monster |
| archetype | [SlayerArchetype][SALink] | Archetype that contains the monster | 

[MonsterLink]: https://github.com/JPCMarques/RSPvMCompanionBot/wiki/Monster
[ICollectionLink]: https://msdn.microsoft.com/pt-br/library/92t2ye13(v=vs.110).aspx
[SMLink]: https://github.com/JPCMarques/RSPvMCompanionBot/wiki/SlayerMaster
[SALink]: https://github.com/JPCMarques/RSPvMCompanionBot/wiki/SlayerArchetype