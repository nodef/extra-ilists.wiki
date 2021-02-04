Picks an arbitrary entry.
[:package:](https://www.npmjs.com/package/@extra-lists/entry)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/entry)
[:vhs:](https://asciinema.org/a/340752)
[:moon:](https://www.npmjs.com/package/@extra-lists/entry.min)
[:scroll:](https://unpkg.com/@extra-lists/entry/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [entry], [isEntry].

<br>

```javascript
lists.entry(x, [r]);
// x: lists
// r: random seed 0->1
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
lists.entry(x);
// [ 'c', 3 ]

lists.entry(x, 0.5);
// [ 'b', 2 ]
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[entry]: https://github.com/nodef/extra-lists/wiki/entry
[isEntry]: https://github.com/nodef/extra-lists/wiki/isEntry
