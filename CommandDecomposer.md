Decomposes the command in 3 main parts:

* **Root**:
  
  This is the name of the command itself, such as `\dt`.

* **Optional arguments**:

  Arguments preceded by `--` and with 0 or more "subarguments": 

  * `--avg` - 0 subargs
  * `--dpm:xxxx` - 1 subarg
  * `--something:<a b  c     d>` - 4 subargs. Cases of 2 or more subargs *must* be surrounded by `<>`, and separated by *at least * one space.    

* **Arguments**:

  Literally everything else.