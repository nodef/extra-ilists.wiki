Keeps first n entries only. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [take], [drop].

<br>

```javascript
lists.take(x, [n]);
// x: lists
// n: number of entries (1)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
lists.take(x, 2).map(c => [...c]);
// [ [ 'a', 'b' ], [ 1, 2 ] ]

lists.take(x, 3).map(c => [...c]);
// [ [ 'a', 'b', 'c' ], [ 1, 2, 3 ] ]
```

<br>
<br>


## References

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.take: lodash](https://lodash.com/docs/4.17.15#take)
- [Array.to: sugarjs](https://sugarjs.com/docs/#/Array/to)

[take]: https://github.com/nodef/extra-lists/wiki/take
[drop]: https://github.com/nodef/extra-lists/wiki/drop
[:running:]: https://npm.runkit.com/@extra-lists/take
[:package:]: https://www.npmjs.com/package/@extra-lists/take
[:moon:]: https://www.npmjs.com/package/@extra-lists/take.min
[:ledger:]: https://unpkg.com/@extra-lists/take/
[:vhs:]: https://asciinema.org/a/340805
