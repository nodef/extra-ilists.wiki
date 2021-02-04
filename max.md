Finds largest value.
[:package:](https://www.npmjs.com/package/@extra-lists/max)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/max)
[:vhs:](https://asciinema.org/a/340780)
[:moon:](https://www.npmjs.com/package/@extra-lists/max.min)
[:scroll:](https://unpkg.com/@extra-lists/max/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [min], [max], [range].

<br>

```javascript
lists.max(x, [fc], [fm]);
// x:  lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
// → [key, value]
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
lists.max(x);
// [ 'b', 2 ]

lists.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 'd', -4 ]

lists.max(x, null, v => Math.abs(v));
// [ 'd', -4 ]
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)

[min]: https://github.com/nodef/extra-lists/wiki/min
[max]: https://github.com/nodef/extra-lists/wiki/max
[range]: https://github.com/nodef/extra-lists/wiki/range
