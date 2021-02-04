Gets first entry.
[:package:](https://www.npmjs.com/package/@extra-lists/head)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/head)
[:vhs:](https://asciinema.org/a/340763)
[:moon:](https://www.npmjs.com/package/@extra-lists/head.min)
[:scroll:](https://unpkg.com/@extra-lists/head/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [head], [tail].

<br>

```javascript
lists.head(x, [ed]);
// x:  lists
// ed: default entry
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
lists.head(x);
// [ 'a', 1 ]

var x = [[], []];
lists.head(x, ['', -1]);
// [ '', -1 ]
```

<br>
<br>


## References

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)
- [_.head: lodash](https://lodash.com/docs/4.17.15#head)
- [Array.first: sugarjs](https://sugarjs.com/docs/#/Array/first)

[head]: https://github.com/nodef/extra-lists/wiki/head
[tail]: https://github.com/nodef/extra-lists/wiki/tail
