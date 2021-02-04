Checks if map has an entry.
[:package:](https://www.npmjs.com/package/@extra-lists/has-entry)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/has-entry)
[:vhs:](https://asciinema.org/a/343732)
[:moon:](https://www.npmjs.com/package/@extra-lists/has-entry.min)
[:scroll:](https://unpkg.com/@extra-lists/has-entry/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [entry], [entries], [hasEntry].

<br>

```javascript
lists.hasEntry(x, e, [fc], [fm]);
// x:  a map
// e:  entry?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, -3]];
lists.hasEntry(x, ['c', 3]);
// false

lists.hasEntry(x, ['c', 3], (a, b) => Math.abs(a) - Math.abs(b));
// true

lists.hasEntry(x, ['c', 3], null, v => Math.abs(v));
// true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[has]: https://github.com/nodef/extra-lists/wiki/has
[hasValue]: https://github.com/nodef/extra-lists/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-lists/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-lists/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-lists/wiki/hasPath
[entry]: https://github.com/nodef/extra-lists/wiki/entry
[entries]: https://github.com/nodef/extra-lists/wiki/entries
