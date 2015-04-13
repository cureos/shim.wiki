Since I am planning a few breaking API changes, I have considered it best to pop up the major version number at the same time.

The following API changes are currently planned:

* Remove the prefix `Set` in those extension methods that are used to substitute missing property setter (issue #17).
* Remove the prefix `Shim` from the so-called *Shim* types, and place them in the `Shim` main namespace instead of `System` main namespace (issues #14 and #16).

The deadline for version 2.0 is not set, but it is likely to be released as soon as the above API changes and the expansion to more platform targets are completed.