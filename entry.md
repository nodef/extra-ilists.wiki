Picks an arbitrary entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [entry], [isEntry].

```javascript
lists.entry(x, [r]);
// x: lists
// r: random seed 0->1
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3]];
entries.entry(x);
// [ 'c', 3 ]

entries.entry(x, 0.5);
// [ 'b', 2 ]
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[:running:]: https://npm.runkit.com/@extra-entries/entry
[:package:]: https://www.npmjs.com/package/@extra-entries/entry
[:moon:]: https://www.npmjs.com/package/@extra-entries/entry.min
[:ledger:]: https://unpkg.com/@extra-entries/entry/
[entry]: https://github.com/nodef/extra-entries/wiki/entry
[isEntry]: https://github.com/nodef/extra-entries/wiki/isEntry
[:vhs:]: https://asciinema.org/a/340350
[:running:]: https://npm.runkit.com/@extra-lists/entry
[:package:]: https://www.npmjs.com/package/@extra-lists/entry
[:moon:]: https://www.npmjs.com/package/@extra-lists/entry.min
[:ledger:]: https://unpkg.com/@extra-lists/entry/
