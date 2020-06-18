Appends entries from all lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [concat], [concat$].

```javascript
lists.concat(...xs);
// xs: n lists
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2]];
var y = [['c', 3], ['d', 4]];
[...entries.concat(x, y)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ], [ 'd', 4 ] ]

var z = [['d', 40], ['e', 50]];
[...entries.concat(x, y, z)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ], [ 'd', 40 ], [ 'e', 50 ] ]
```

### references

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)

[:running:]: https://npm.runkit.com/@extra-entries/concat
[:package:]: https://www.npmjs.com/package/@extra-entries/concat
[:moon:]: https://www.npmjs.com/package/@extra-entries/concat.min
[:ledger:]: https://unpkg.com/@extra-entries/concat/
[concat]: https://github.com/nodef/extra-entries/wiki/concat
[concat$]: https://github.com/nodef/extra-entries/wiki/concat$
[:vhs:]: https://asciinema.org/a/340344
[:running:]: https://npm.runkit.com/@extra-lists/concat
[:package:]: https://www.npmjs.com/package/@extra-lists/concat
[:moon:]: https://www.npmjs.com/package/@extra-lists/concat.min
[:ledger:]: https://unpkg.com/@extra-lists/concat/
