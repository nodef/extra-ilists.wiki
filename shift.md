Removes first entry.
[:package:](https://www.npmjs.com/package/@extra-lists/shift)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/shift)
[:vhs:](https://asciinema.org/a/340797)
[:moon:](https://www.npmjs.com/package/@extra-lists/shift.min)
[:scroll:](https://unpkg.com/@extra-lists/shift/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

<br>

```javascript
lists.shift(x);
// x: lists
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
lists.shift(x).map(c => [...c]);
// [ [ 'b', 'c' ], [ 2, 3 ] ]

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
lists.shift(x).map(c => [...c]);
// [ [ 'b', 'c', 'd' ], [ 2, 3, 4 ] ]
```

<br>
<br>


## References

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)
