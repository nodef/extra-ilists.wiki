Finds smallest and largest entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [min], [max], [range].

<br>

```javascript
lists.range(x, [fc], [fm]);
// x:  lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
// --> [smallest, largest]
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
lists.range(x);
// [ [ 'd', -4 ], [ 'b', 2 ] ]

lists.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ [ 'a', 1 ], [ 'd', -4 ] ]

lists.range(x, null, v => Math.abs(v));
// [ [ 'a', 1 ], [ 'd', -4 ] ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)

[min]: https://github.com/nodef/extra-lists/wiki/min
[max]: https://github.com/nodef/extra-lists/wiki/max
[range]: https://github.com/nodef/extra-lists/wiki/range
[:running:]: https://npm.runkit.com/@extra-lists/range
[:package:]: https://www.npmjs.com/package/@extra-lists/range
[:moon:]: https://www.npmjs.com/package/@extra-lists/range.min
[:ledger:]: https://unpkg.com/@extra-lists/range/
[:vhs:]: https://asciinema.org/a/340784
