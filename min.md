Finds smallest entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [min], [max], [range].

<br>

```javascript
lists.min(x, [fc], [fm]);
// x:  lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
// --> [key, value]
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
[:running:]: https://npm.runkit.com/@extra-lists/min
[:package:]: https://www.npmjs.com/package/@extra-lists/min
[:moon:]: https://www.npmjs.com/package/@extra-lists/min.min
[:ledger:]: https://unpkg.com/@extra-lists/min/
[:vhs:]: https://asciinema.org/a/340781
