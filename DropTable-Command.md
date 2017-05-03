The DropTable command is meant to provide a wide array of information about a monster's drop table, such as average gp/hr, based on KPM (Kills per Minute) and DPM (Damage per Minute).

Its usage is as follows:

`\(droptable|dt) monstername [optional args] `

Returns a droptable with expected item value (taking into account item rarity and GE price), and an expected value per kill. Do note that this is a conservative estimate - the actual value per kill may be (much) higher.

`\droptable` and `\dt` are equivalent.

### Optional args

* `--sort:[!](a|v|d)`:

  Sorts the drop table's items according to `a`lphabetical order, `d`rop rate, or by `v`alue. If `!` precedes `a`, `v` or `d` the order is reversed. By default, the order goes from lowest to highest value/drop rate, and from a-z.

* `--charms`/`--charmsX`:

  Returns the charm drop table, and expected number of charms per task (alongside the regular drop table with `--charms`, by itself with `--charmsX`).

* `--kc:<kill_number>`:

  Makes the command consider the supplied number of kills (`kill_number`, must be a positive integer >= 1). By default, already considers `kill_number=1`. Works with `--charms(X)`.

* `--dpm:<damage>`:

  Makes the command consider a number of kills corresponding to `damage*60/monster_hp`. `--kc` is ignored if used alongside this. Works with `--charms(X)`.

* `--avg`:

  Makes the command only return the average drop value and/or charm drops. `--sort` is ignored if used alongside this.