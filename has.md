Checks if lists has a key.
[:package:](https://www.npmjs.com/package/@extra-lists/has)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/has)
[:vhs:](https://asciinema.org/a/343731)
[:moon:](https://www.npmjs.com/package/@extra-lists/has.min)
[:scroll:](https://unpkg.com/@extra-lists/has/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [key], [keys], [has].

<br>

```javascript
lists.has(x, k);
// x: lists
// k: key?
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, -3]];
lists.has(x, 'd');
// false

lists.has(x, 'c');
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
[key]: https://github.com/nodef/extra-lists/wiki/key
[keys]: https://github.com/nodef/extra-lists/wiki/keys
