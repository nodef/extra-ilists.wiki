Keeps first n entries only. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [take], [take$].<br>
> Similar: [take], [drop].

```javascript
lists.take(x, [n]);
// x: lists
// n: number of entries (1)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
[...entries.take(x, 2)];
// [ [ 'a', 1 ], [ 'b', 2 ] ]

[...entries.take(x, 3)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ] ]
```

### references

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.take: lodash](https://lodash.com/docs/4.17.15#take)
- [Array.to: sugarjs](https://sugarjs.com/docs/#/Array/to)

[:running:]: https://npm.runkit.com/@extra-entries/take
[:package:]: https://www.npmjs.com/package/@extra-entries/take
[:moon:]: https://www.npmjs.com/package/@extra-entries/take.min
[:ledger:]: https://unpkg.com/@extra-entries/take/
[take]: https://github.com/nodef/extra-entries/wiki/take
[take$]: https://github.com/nodef/extra-entries/wiki/take$
[drop]: https://github.com/nodef/extra-entries/wiki/drop
[:vhs:]: https://asciinema.org/a/340403
[:running:]: https://npm.runkit.com/@extra-lists/take
[:package:]: https://www.npmjs.com/package/@extra-lists/take
[:moon:]: https://www.npmjs.com/package/@extra-lists/take.min
[:ledger:]: https://unpkg.com/@extra-lists/take/
