Picks an arbitrary key.
[:package:](https://www.npmjs.com/package/@extra-lists/key)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/key)
[:vhs:](https://asciinema.org/a/340776)
[:moon:](https://www.npmjs.com/package/@extra-lists/key.min)
[:scroll:](https://unpkg.com/@extra-lists/key/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [key], [keys], [isKey].

<br>

```javascript
lists.key(x, [r]);
// x: lists
// r: random seed 0->1
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
lists.key(x);
// 'c'

lists.key(x, 0.5);
// 'b'
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[key]: https://github.com/nodef/extra-lists/wiki/key
[keys]: https://github.com/nodef/extra-lists/wiki/keys
[isKey]: https://github.com/nodef/extra-lists/wiki/isKey
