Finds largest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [min], [max], [range].

```javascript
lists.max(x, [fc], [fm]);
// x:  lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
// --> [key, value]
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', -3], ['d', -4]];
entries.max(x);
// [ 'b', 2 ]

entries.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 'd', -4 ]

entries.max(x, null, v => Math.abs(v));
// [ 'd', -4 ]
```

### references

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)

[:running:]: https://npm.runkit.com/@extra-entries/max
[:package:]: https://www.npmjs.com/package/@extra-entries/max
[:moon:]: https://www.npmjs.com/package/@extra-entries/max.min
[:ledger:]: https://unpkg.com/@extra-entries/max/
[min]: https://github.com/nodef/extra-entries/wiki/min
[max]: https://github.com/nodef/extra-entries/wiki/max
[range]: https://github.com/nodef/extra-entries/wiki/range
[:vhs:]: https://asciinema.org/a/340379
[:running:]: https://npm.runkit.com/@extra-lists/max
[:package:]: https://www.npmjs.com/package/@extra-lists/max
[:moon:]: https://www.npmjs.com/package/@extra-lists/max.min
[:ledger:]: https://unpkg.com/@extra-lists/max/
