Removes first n entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [drop], [drop$].<br>
> Similar: [take], [drop].

```javascript
lists.drop(x, [n]);
// x: lists
// n: number of entries (1)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]];
[...entries.drop(x, 2)];
// [ [ 'c', 3 ], [ 'd', 4 ], [ 'e', 5 ] ]

[...entries.drop(x, 3)];
// [ [ 'd', 4 ], [ 'e', 5 ] ]
```

### references

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.drop: lodash](https://lodash.com/docs/4.17.15#drop)

[:running:]: https://npm.runkit.com/@extra-entries/drop
[:package:]: https://www.npmjs.com/package/@extra-entries/drop
[:moon:]: https://www.npmjs.com/package/@extra-entries/drop.min
[:ledger:]: https://unpkg.com/@extra-entries/drop/
[drop]: https://github.com/nodef/extra-entries/wiki/drop
[drop$]: https://github.com/nodef/extra-entries/wiki/drop$
[take]: https://github.com/nodef/extra-entries/wiki/take
[:vhs:]: https://asciinema.org/a/340348
[:running:]: https://npm.runkit.com/@extra-lists/drop
[:package:]: https://www.npmjs.com/package/@extra-lists/drop
[:moon:]: https://www.npmjs.com/package/@extra-lists/drop.min
[:ledger:]: https://unpkg.com/@extra-lists/drop/
