Finds smallest entry.
[:package:](https://www.npmjs.com/package/@extra-lists/min)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/min)
[:vhs:](https://asciinema.org/a/340781)
[:moon:](https://www.npmjs.com/package/@extra-lists/min.min)
[:scroll:](https://unpkg.com/@extra-lists/min/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [min], [max], [range].

<br>

```javascript
lists.min(x, [fc], [fm]);
// x:  lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
// → [key, value]
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
lists.min(x);
// [ 'd', -4 ]

lists.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 'a', 1 ]

lists.min(x, null, v => Math.abs(v));
// [ 'a', 1 ]
```

<br>
<br>


## References

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [Array.min: sugarjs](https://sugarjs.com/docs/#/Array/min)

[min]: https://github.com/nodef/extra-lists/wiki/min
[max]: https://github.com/nodef/extra-lists/wiki/max
[range]: https://github.com/nodef/extra-lists/wiki/range
