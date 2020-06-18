Deletes an entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [remove], [remove$].<br>
> Similar: [get], [set], [remove].

```javascript
lists.remove(x, k);
// x: lists
// k: key
```

```javascript
const entries = require('extra-entries');

var x = [['a', 2], ['b', 4], ['c', 6], ['d', 8]];
[...entries.remove(x, 'b')];
// [ [ 'a', 2 ], [ 'c', 6 ], [ 'd', 8 ] ]

[...entries.remove(x, 'd')];
// [ [ 'a', 2 ], [ 'b', 4 ], [ 'c', 6 ] ]
```

### references

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[:running:]: https://npm.runkit.com/@extra-entries/remove
[:package:]: https://www.npmjs.com/package/@extra-entries/remove
[:moon:]: https://www.npmjs.com/package/@extra-entries/remove.min
[:ledger:]: https://unpkg.com/@extra-entries/remove/
[remove]: https://github.com/nodef/extra-entries/wiki/remove
[remove$]: https://github.com/nodef/extra-entries/wiki/remove$
[get]: https://github.com/nodef/extra-entries/wiki/get
[set]: https://github.com/nodef/extra-entries/wiki/set
[:vhs:]: https://asciinema.org/a/340387
[:running:]: https://npm.runkit.com/@extra-lists/remove
[:package:]: https://www.npmjs.com/package/@extra-lists/remove
[:moon:]: https://www.npmjs.com/package/@extra-lists/remove.min
[:ledger:]: https://unpkg.com/@extra-lists/remove/
