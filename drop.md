Removes first n entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [take], [drop].

<br>

```javascript
lists.drop(x, [n]);
// x: lists
// n: number of entries (1)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd', 'e'], [1, 2, 3, 4, 5]];
lists.drop(x, 2).map(c => [...c]);
// [ [ 'c', 'd', 'e' ], [ 3, 4, 5 ] ]

lists.drop(x, 3).map(c => [...c]);
// [ [ 'd', 'e' ], [ 4, 5 ] ]
```

<br>
<br>


## References

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.drop: lodash](https://lodash.com/docs/4.17.15#drop)

[drop]: https://github.com/nodef/extra-lists/wiki/drop
[take]: https://github.com/nodef/extra-lists/wiki/take
[:running:]: https://npm.runkit.com/@extra-lists/drop
[:package:]: https://www.npmjs.com/package/@extra-lists/drop
[:moon:]: https://www.npmjs.com/package/@extra-lists/drop.min
[:ledger:]: https://unpkg.com/@extra-lists/drop/
[:vhs:]: https://asciinema.org/a/340751
