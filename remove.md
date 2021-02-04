Deletes an entry.
[:package:](https://www.npmjs.com/package/@extra-lists/remove)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/remove)
[:vhs:](https://asciinema.org/a/340788)
[:moon:](https://www.npmjs.com/package/@extra-lists/remove.min)
[:scroll:](https://unpkg.com/@extra-lists/remove/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [get], [set], [remove].

<br>

```javascript
lists.remove(x, k);
// x: lists
// k: key
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [2, 4, 6, 8]];
lists.remove(x, 'b');
// [ [ 'a', 'c', 'd' ], [ 2, 6, 8 ] ]

lists.remove(x, 'd');
// [ [ 'a', 'b', 'c' ], [ 2, 4, 6 ] ]
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[remove]: https://github.com/nodef/extra-lists/wiki/remove
[get]: https://github.com/nodef/extra-lists/wiki/get
[set]: https://github.com/nodef/extra-lists/wiki/set
