Checks if any value satisfies a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [some], [every].

<br>

```javascript
lists.some(x, [ft]);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
lists.some(x, v => v > 10);
// false

lists.some(x, v => v < 0);
// true
```

<br>
<br>


## References

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)
- [Array.some: sugarjs](https://sugarjs.com/docs/#/Array/some)

[some]: https://github.com/nodef/extra-lists/wiki/some
[every]: https://github.com/nodef/extra-lists/wiki/every
[:running:]: https://npm.runkit.com/@extra-lists/some
[:package:]: https://www.npmjs.com/package/@extra-lists/some
[:moon:]: https://www.npmjs.com/package/@extra-lists/some.min
[:ledger:]: https://unpkg.com/@extra-lists/some/
[:vhs:]: https://asciinema.org/a/340799
