The Demon Group config files can be found (by default) at /etc/basicinit/groups/_name_.dg.

The file is in the normal config file format.

There are 4 values that can be set:

***
_name_: Sets the name of the demon group. The last occurrence is the valid one.
***
_required_demon_: Adds a required demon.
***
_required_demon_group_: Adds a required demon group. If the case is unsolvable, undefined behavior occurs. (TODO: have this auto-solve)
***
_demon_: Adds a demon (to be started)
***

At minimum, a demon group must at least define _name_ and 1 _demon_.