Finds smallest and largest entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [min], [max], [range].

```javascript
lists.range(x, [fc], [fm]);
// x:  lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
// --> [smallest, largest]
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', -3], ['d', -4]];
entries.range(x);
// [ [ 'd', -4 ], [ 'b', 2 ] ]

entries.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ [ 'a', 1 ], [ 'd', -4 ] ]

entries.range(x, null, v => Math.abs(v));
// [ [ 'a', 1 ], [ 'd', -4 ] ]
```

### references

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)

[:running:]: https://npm.runkit.com/@extra-entries/range
[:package:]: https://www.npmjs.com/package/@extra-entries/range
[:moon:]: https://www.npmjs.com/package/@extra-entries/range.min
[:ledger:]: https://unpkg.com/@extra-entries/range/
[min]: https://github.com/nodef/extra-entries/wiki/min
[max]: https://github.com/nodef/extra-entries/wiki/max
[range]: https://github.com/nodef/extra-entries/wiki/range
[:vhs:]: https://asciinema.org/a/340383
[:running:]: https://npm.runkit.com/@extra-lists/range
[:package:]: https://www.npmjs.com/package/@extra-lists/range
[:moon:]: https://www.npmjs.com/package/@extra-lists/range.min
[:ledger:]: https://unpkg.com/@extra-lists/range/
