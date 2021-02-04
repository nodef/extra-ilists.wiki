Exchanges two values.
[:package:](https://www.npmjs.com/package/@extra-lists/swap)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/swap)
[:vhs:](https://asciinema.org/a/340802)
[:moon:](https://www.npmjs.com/package/@extra-lists/swap.min)
[:scroll:](https://unpkg.com/@extra-lists/swap/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

<br>

```javascript
lists.swap(x, k, l);
// x: lists
// k: a key
// l: another key
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
lists.swap(x, 'a', 'b').map(c => [...c]);
// [ [ 'b', 'a', 'c', 'd' ], [ 1, 2, 3, 4 ] ]

lists.swap(x, 'a', 'd').map(c => [...c]);
// [ [ 'd', 'b', 'c', 'a' ], [ 1, 2, 3, 4 ] ]
```

<br>
<br>


## References

- [List-Extra.swapAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#swapAt)
- [Collections.swap: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#swap(java.util.List,%20int,%20int))
- [pure-swap: @alferov](https://www.npmjs.com/package/pure-swap)
