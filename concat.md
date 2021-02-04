Appends entries from all lists.
[:package:](https://www.npmjs.com/package/@extra-lists/concat)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/concat)
[:vhs:](https://asciinema.org/a/340747)
[:moon:](https://www.npmjs.com/package/@extra-lists/concat.min)
[:scroll:](https://unpkg.com/@extra-lists/concat/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

<br>

```javascript
lists.concat(...xs);
// xs: n lists
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b'], [1, 2]];
var y = [['c', 'd'], [3, 4]];
lists.concat(x, y).map(c => [...c]);
// [ [ 'a', 'b', 'c', 'd' ], [ 1, 2, 3, 4 ] ]

var z = [['d', 'e'], [40, 50]];
// [ [ 'a', 'b', 'c', 'd', 'd', 'e' ], [ 1, 2, 3, 4, 40, 50 ] ]
```

<br>
<br>


## References

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)
