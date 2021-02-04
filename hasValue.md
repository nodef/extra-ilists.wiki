Checks if lists has a value.
[:package:](https://www.npmjs.com/package/@extra-lists/has-value)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/has-value)
[:vhs:](https://asciinema.org/a/343735)
[:moon:](https://www.npmjs.com/package/@extra-lists/has-value.min)
[:scroll:](https://unpkg.com/@extra-lists/has-value/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [value], [values], [hasValue].

<br>

```javascript
lists.hasValue(x, v, [fc], [fm]);
// x:  lists
// v:  value?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, -3]];
lists.hasValue(x, 3);
// false

lists.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true

lists.hasValue(x, 3, null, v => Math.abs(v));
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
[value]: https://github.com/nodef/extra-lists/wiki/value
[values]: https://github.com/nodef/extra-lists/wiki/values
