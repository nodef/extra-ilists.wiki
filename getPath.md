Gets value at path in nested lists.
[:package:](https://www.npmjs.com/package/@extra-lists/get-path)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/get-path)
[:vhs:](https://asciinema.org/a/343728)
[:moon:](https://www.npmjs.com/package/@extra-lists/get-path.min)
[:scroll:](https://unpkg.com/@extra-lists/get-path/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [hasPath], [getPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
lists.getPath(x, p);
// x: nested lists
// p: path
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [2, 4, 6]];
var y = [['x', 'e', 'f'], [x, 10, 12]];
lists.getPath(y, ['e']);
// 10

lists.getPath(y, ['x', 'b']);
// 4

lists.getPath(y, ['x', 'b', 'c']);
// undefined
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[get]: https://github.com/nodef/extra-lists/wiki/get
[set]: https://github.com/nodef/extra-lists/wiki/set
[remove]: https://github.com/nodef/extra-lists/wiki/remove
[getAll]: https://github.com/nodef/extra-lists/wiki/getAll
[getPath]: https://github.com/nodef/extra-lists/wiki/getPath
[hasPath]: https://github.com/nodef/extra-lists/wiki/hasPath
