Gets lists without the first entry.
[:package:](https://www.npmjs.com/package/@extra-lists/tail)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/tail)
[:vhs:](https://asciinema.org/a/340804)
[:moon:](https://www.npmjs.com/package/@extra-lists/tail.min)
[:scroll:](https://unpkg.com/@extra-lists/tail/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [head], [tail].

<br>

```javascript
lists.tail(x);
// x: lists
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
lists.tail(x).map(c => [...c]);
// [ [ 'b', 'c' ], [ 2, 3 ] ]

var x = [['a'], [1]];
lists.tail(x).map(c => [...c]);
// [ [], [] ]
```

<br>
<br>


## References

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)

[head]: https://github.com/nodef/extra-lists/wiki/head
[tail]: https://github.com/nodef/extra-lists/wiki/tail
