Counts occurrences of values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [count], [countAs].

```javascript
lists.countAs(x, [fm]);
// x:  lists
// fm: map function (v, k, x)
// --> Map {value => count}
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 1], ['c', 2], ['d', 2], ['e', 4]];
entries.countAs(x);
// Map(3) { 1 => 2, 2 => 2, 4 => 1 }

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
entries.countAs(x, v => v % 2);
// Map(2) { 1 => 2, 0 => 2 }
```

### references

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[:running:]: https://npm.runkit.com/@extra-entries/count-as
[:package:]: https://www.npmjs.com/package/@extra-entries/count-as
[:moon:]: https://www.npmjs.com/package/@extra-entries/count-as.min
[:ledger:]: https://unpkg.com/@extra-entries/count-as/
[count]: https://github.com/nodef/extra-entries/wiki/count
[countAs]: https://github.com/nodef/extra-entries/wiki/countAs
[:vhs:]: https://asciinema.org/a/340346
[:running:]: https://npm.runkit.com/@extra-lists/count-as
[:package:]: https://www.npmjs.com/package/@extra-lists/count-as
[:moon:]: https://www.npmjs.com/package/@extra-lists/count-as.min
[:ledger:]: https://unpkg.com/@extra-lists/count-as/
