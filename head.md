Gets first entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [head], [tail].

```javascript
lists.head(x, [ed]);
// x:  lists
// ed: default entry
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3]];
entries.head(x);
// [ 'a', 1 ]

var x = [];
entries.head(x, ['', -1]);
// [ '', -1 ]
```

### references

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)
- [_.head: lodash](https://lodash.com/docs/4.17.15#head)
- [Array.first: sugarjs](https://sugarjs.com/docs/#/Array/first)

[:running:]: https://npm.runkit.com/@extra-entries/head
[:package:]: https://www.npmjs.com/package/@extra-entries/head
[:moon:]: https://www.npmjs.com/package/@extra-entries/head.min
[:ledger:]: https://unpkg.com/@extra-entries/head/
[head]: https://github.com/nodef/extra-entries/wiki/head
[tail]: https://github.com/nodef/extra-entries/wiki/tail
[:vhs:]: https://asciinema.org/a/340363
[:running:]: https://npm.runkit.com/@extra-lists/head
[:package:]: https://www.npmjs.com/package/@extra-lists/head
[:moon:]: https://www.npmjs.com/package/@extra-lists/head.min
[:ledger:]: https://unpkg.com/@extra-lists/head/
