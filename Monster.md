
| Variable   | Type   | Function                                   |
|:----------:|:------:|:------------------------------------------:|
| name       | string | The monster's name.                        |
| examine    | string | The monster's examine text.                |
| wikiUrl    | string | Link to the monster's wiki page.           |
| thumbUrl   | string | Link to the monster's thumbnail.           |
| hp         | int    | The monster's health points.               |
| combatExp  | float  | Combat exp gained by killing this monster. |
| dropTable  | [ICollection](https://msdn.microsoft.com/pt-br/library/92t2ye13(v=vs.110).aspx)<[DropTable](https://github.com/JPCMarques/RSPvMCompanionBot/wiki/DropTable)> | List of the monster's drop tables. |