Lists all key-value pairs.
[:package:](https://www.npmjs.com/package/@extra-lists/entries)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/entries)
[:vhs:](https://asciinema.org/a/341143)
[:moon:](https://www.npmjs.com/package/@extra-lists/entries.min)
[:scroll:](https://unpkg.com/@extra-lists/entries/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [keys], [values], [entries].

<br>

```javascript
lists.entries(x);
// x: lists
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
[...lists.entries(x)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[keys]: https://github.com/nodef/extra-lists/wiki/keys
[values]: https://github.com/nodef/extra-lists/wiki/values
[entries]: https://github.com/nodef/extra-lists/wiki/entries
