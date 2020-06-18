Checks if all values satisfy a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [some], [every].

```javascript
lists.every(x, ft);
// x:  lists
// ft: test function (v, k ,x)
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 1], ['b', 2], ['c', -3], ['d', -4]];
lists.every(x, v => v > 0);
// false

lists.every(x, v => v > -10);
// true
```

### references

- [Array.prototype.every: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
- [all: Python](https://docs.python.org/3/library/functions.html#all)
- [Array.every: sugarjs](https://sugarjs.com/docs/#/Array/every)
- [Array.none: sugarjs](https://sugarjs.com/docs/#/Array/none)

[some]: https://github.com/nodef/extra-lists/wiki/some
[every]: https://github.com/nodef/extra-lists/wiki/every
[:vhs:]: https://asciinema.org/a/340351
[:running:]: https://npm.runkit.com/@extra-lists/every
[:package:]: https://www.npmjs.com/package/@extra-lists/every
[:moon:]: https://www.npmjs.com/package/@extra-lists/every.min
[:ledger:]: https://unpkg.com/@extra-lists/every/
