Sets value at key.
[:package:](https://www.npmjs.com/package/@extra-lists/set)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/set)
[:vhs:](https://asciinema.org/a/340796)
[:moon:](https://www.npmjs.com/package/@extra-lists/set.min)
[:scroll:](https://unpkg.com/@extra-lists/set/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [get], [set], [remove].

<br>

```javascript
lists.set(x, k, v);
// x: lists
// k: key
// v: value
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [2, 4, 6, 8]];
lists.set(x, 'b', 40);
// [ [ 'a', 'b', 'c', 'd' ], [ 2, 40, 6, 8 ] ]

lists.set(x, 'd', 80);
// [ [ 'a', 'b', 'c', 'd' ], [ 2, 4, 6, 80 ] ]
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[set]: https://github.com/nodef/extra-lists/wiki/set
[get]: https://github.com/nodef/extra-lists/wiki/get
[remove]: https://github.com/nodef/extra-lists/wiki/remove
