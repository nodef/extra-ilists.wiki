Creates lists from entries.
[:package:](https://www.npmjs.com/package/@extra-lists/from-entries)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/from-entries)
[:vhs:](https://asciinema.org/a/341144)
[:moon:](https://www.npmjs.com/package/@extra-lists/from-entries.min)
[:scroll:](https://unpkg.com/@extra-lists/from-entries/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

<br>

```javascript
lists.fromEntries(es);
// es: entries
```

```javascript
const lists = require('extra-lists');

var es = [['a', 1], ['b', 2], ['c', 3]];
lists.fromEntries(es).map(c => [...c]);
// [ [ 'a', 'b', 'c' ], [ 1, 2, 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)
