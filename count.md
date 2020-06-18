Counts values which satisfy a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [count], [countAs].

```javascript
lists.count(x, ft);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 1], ['c', 2], ['d', 2], ['e', 4]];
entries.count(x, v => v % 2 === 1);
// 2

entries.count(x, v => v % 2 === 0);
// 3
```

### references

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [Array.count: sugarjs](https://sugarjs.com/docs/#/Array/count)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[:running:]: https://npm.runkit.com/@extra-entries/count
[:package:]: https://www.npmjs.com/package/@extra-entries/count
[:moon:]: https://www.npmjs.com/package/@extra-entries/count.min
[:ledger:]: https://unpkg.com/@extra-entries/count/
[count]: https://github.com/nodef/extra-entries/wiki/count
[countAs]: https://github.com/nodef/extra-entries/wiki/countAs
[:vhs:]: https://asciinema.org/a/340345
[:running:]: https://npm.runkit.com/@extra-lists/count
[:package:]: https://www.npmjs.com/package/@extra-lists/count
[:moon:]: https://www.npmjs.com/package/@extra-lists/count.min
[:ledger:]: https://unpkg.com/@extra-lists/count/
