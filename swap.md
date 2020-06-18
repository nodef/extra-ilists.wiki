Exchanges two values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [swap], [swap$].

```javascript
lists.swap(x, k, l);
// x: lists
// k: a key
// l: another key
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
[...entries.swap(x, 'a', 'b')];
// [ [ 'a', 2 ], [ 'b', 1 ], [ 'c', 3 ], [ 'd', 4 ] ]

[...entries.swap(x, 'a', 'd')];
// [ [ 'a', 4 ], [ 'b', 2 ], [ 'c', 3 ], [ 'd', 1 ] ]
```

### references

- [List-Extra.swapAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#swapAt)
- [Collections.swap: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#swap(java.util.List,%20int,%20int))
- [pure-swap: @alferov](https://www.npmjs.com/package/pure-swap)

[:running:]: https://npm.runkit.com/@extra-entries/swap
[:package:]: https://www.npmjs.com/package/@extra-entries/swap
[:moon:]: https://www.npmjs.com/package/@extra-entries/swap.min
[:ledger:]: https://unpkg.com/@extra-entries/swap/
[swap]: https://github.com/nodef/extra-entries/wiki/swap
[swap$]: https://github.com/nodef/extra-entries/wiki/swap$
[:vhs:]: https://asciinema.org/a/340400
[:running:]: https://npm.runkit.com/@extra-lists/swap
[:package:]: https://www.npmjs.com/package/@extra-lists/swap
[:moon:]: https://www.npmjs.com/package/@extra-lists/swap.min
[:ledger:]: https://unpkg.com/@extra-lists/swap/
