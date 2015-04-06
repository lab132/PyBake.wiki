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
* [E0202: Hide inherited member](http://pylint-messages.wikidot.com/messages:e0202)
* [I0011: Warning about disabling a pylint error/warning](http://pylint-messages.wikidot.com/messages:i0011)

* (Deprecated) Warnings excluded per default by pylintrc: E1608,W1627,E1601,E1603,E1602,E1605,E1604,E1607,E1606,W1621,W1620,W1623,W1622,W1625,W1624,W1609,W1608,W1607,W1606,W1605,W1604,W1603,W1602,W1601,W1639,W1640,I0021,W1638,I0020,W1618,W1619,W1630,W1626,W1637,W1634,W1635,W1610,W1611,W1612,W1613,W1614,W1615,W1616,W1617,W1632,W1633,W0704,W1628,W1629,W1636