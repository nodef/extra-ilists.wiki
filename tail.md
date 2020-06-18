Gets lists without the first entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [head], [tail].

```javascript
lists.tail(x);
// x: lists
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3]];
[...entries.tail(x)];
// [ [ 'b', 2 ], [ 'c', 3 ] ]

var x = [['a', 1]];
[...entries.tail(x)];
// []
```

### references

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)

[:running:]: https://npm.runkit.com/@extra-entries/tail
[:package:]: https://www.npmjs.com/package/@extra-entries/tail
[:moon:]: https://www.npmjs.com/package/@extra-entries/tail.min
[:ledger:]: https://unpkg.com/@extra-entries/tail/
[head]: https://github.com/nodef/extra-entries/wiki/head
[tail]: https://github.com/nodef/extra-entries/wiki/tail
[:vhs:]: https://asciinema.org/a/340402
[:running:]: https://npm.runkit.com/@extra-lists/tail
[:package:]: https://www.npmjs.com/package/@extra-lists/tail
[:moon:]: https://www.npmjs.com/package/@extra-lists/tail.min
[:ledger:]: https://unpkg.com/@extra-lists/tail/
