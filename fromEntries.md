Creates map from entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [from$], [fromLists].

```javascript
map.from(es);
// es: entries
```

```javascript
const lists = require('extra-lists');

var es = [['a', 1], ['b', 2], ['c', 3]];
lists.fromEntries(es).map(c => [...c]);
// [ [ 'a', 'b', 'c' ], [ 1, 2, 3 ] ]
```

### references

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[:running:]: https://npm.runkit.com/@extra-map/from
[:package:]: https://www.npmjs.com/package/@extra-map/from
[:moon:]: https://www.npmjs.com/package/@extra-map/from.min
[:ledger:]: https://unpkg.com/@extra-map/from/
[from]: https://github.com/nodef/extra-map/wiki/from
[fromLists]: https://github.com/nodef/extra-map/wiki/fromLists
[from$]: https://github.com/nodef/extra-map/wiki/from$
[:vhs:]: https://asciinema.org/a/340663
