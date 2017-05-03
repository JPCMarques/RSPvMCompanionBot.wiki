| Variable   | Type   | Function                                   |
|:----------:|:------:|:------------------------------------------:|
| name       | string | Name of the slayer master. |
| slayerLvl  | int | Slayer level required to access the master. |
| totalWeight | int | Total weight of tasks the master assigns. |
| assignments | [Dictionary][DictLink]<[SlayerMasterAssignment][SMALink], int> | Tasks this master can assign, mapped to their respective weights. |



[DictLink]: https://msdn.microsoft.com/pt-br/library/xfhwa508(v=vs.110).aspx
[ICollectionLink]: https://msdn.microsoft.com/pt-br/library/92t2ye13(v=vs.110).aspx
[SMALink]: https://github.com/JPCMarques/RSPvMCompanionBot/wiki/SlayerMasterAssignment