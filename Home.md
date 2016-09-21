### Known Issues

* There is some lag while the gear list is shown (possibly unfixable due to slow angular DOM manipulation)
* Displays a blank page for certain browsers (report of iOS 9.3.5 unable to load the calculator on any browser). Needs investigation.

### Planned Features

* Smarter/sortable gear list
* Preview situational ability effects (Comeback, Tenacity, Last-Ditch Effort, Opening Gambit)

### Todo

* Refactor messy implementation of speed penalty & weapon calcs
* **Clean up**
 - Convert stats into callable functions with given parameters (this will help clean up damage calcs)
 - Fix hacky HTML
* Change gear data implementation to allow for smarter filtering