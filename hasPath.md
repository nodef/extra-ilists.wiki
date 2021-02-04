Checks if nested lists has a path.
[:package:](https://www.npmjs.com/package/@extra-lists/has-path)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/has-path)
[:vhs:](https://asciinema.org/a/343729)
[:moon:](https://www.npmjs.com/package/@extra-lists/has-path.min)
[:scroll:](https://unpkg.com/@extra-lists/has-path/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [hasPath], [getPath].

<br>

```javascript
lists.hasPath(x, p);
// x: nested lists
// p: path
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [2, 4, 6]];
var y = [['x', 'e', 'f'], [x, 10, 12]];
lists.hasPath(y, ['e']);
// true

lists.hasPath(y, ['x', 'b']);
// true

lists.hasPath(y, ['x', 'b', 'c']);
// false
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[has]: https://github.com/nodef/extra-lists/wiki/has
[hasValue]: https://github.com/nodef/extra-lists/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-lists/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-lists/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-lists/wiki/hasPath
[getPath]: https://github.com/nodef/extra-lists/wiki/getPath
