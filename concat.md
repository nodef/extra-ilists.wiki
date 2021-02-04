Appends entries from all lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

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

[concat]: https://github.com/nodef/extra-lists/wiki/concat
[:running:]: https://npm.runkit.com/@extra-lists/concat
[:package:]: https://www.npmjs.com/package/@extra-lists/concat
[:moon:]: https://www.npmjs.com/package/@extra-lists/concat.min
[:ledger:]: https://unpkg.com/@extra-lists/concat/
[:vhs:]: https://asciinema.org/a/340747
