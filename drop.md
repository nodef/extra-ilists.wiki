Removes first n entries.
[:package:](https://www.npmjs.com/package/@extra-lists/drop)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/drop)
[:vhs:](https://asciinema.org/a/340751)
[:moon:](https://www.npmjs.com/package/@extra-lists/drop.min)
[:scroll:](https://unpkg.com/@extra-lists/drop/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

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
