# PEP 8

PyBake follows in general the PEP8 code style conventions with a few changes listed below.
There is a `pylintrc` file for pylinters.

* Max Line Length is `120` Characters
* Indentation is `2 Spaces` per block
* Any names are `camelCase`

Excluded Warnings:

* All Refactor Warnings: `R`
* [E1101: Object has no member `xy`](http://pylint-messages.wikidot.com/messages:e1101)
* [E1125: Missing mandatory keyword argument](http://pylint-messages.wikidot.com/messages:e1125)
* [W0611: Unused Import] (http://pylint-messages.wikidot.com/messages:w0611)
* [W0614: Unused import `xy` from Wildcard import] (http://pylint-messages.wikidot.com/messages:w0614)
* [W0401: Wildcart import `xy`] (http://pylint-messages.wikidot.com/messages:w0401)
* [W0613: Unused variable `xy`] (http://pylint-messages.wikidot.com/messages:w0613)