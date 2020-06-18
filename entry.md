Picks an arbitrary entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [entry], [isEntry].

```javascript
lists.entry(x, [r]);
// x: lists
// r: random seed 0->1
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 1], ['b', 2], ['c', 3]];
lists.entry(x);
// [ 'c', 3 ]

lists.entry(x, 0.5);
// [ 'b', 2 ]
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[entry]: https://github.com/nodef/extra-lists/wiki/entry
[isEntry]: https://github.com/nodef/extra-lists/wiki/isEntry
[:vhs:]: https://asciinema.org/a/340350
[:running:]: https://npm.runkit.com/@extra-lists/entry
[:package:]: https://www.npmjs.com/package/@extra-lists/entry
[:moon:]: https://www.npmjs.com/package/@extra-lists/entry.min
[:ledger:]: https://unpkg.com/@extra-lists/entry/
