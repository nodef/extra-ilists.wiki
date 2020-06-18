Flattens nested lists to given depth. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [flat], [flatMap].

```javascript
lists.flat(x, [n], [fm], [ft]);
// x:  nested lists
// n:  maximum depth (-1)
// fm: map function (v, k, x)
// ft: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [
  ['ab', [['a', 1], ['b', 2]]],
  ['cde', [['c', 3], ['de', [['d', 4], ['e', [['e', 5]]]]]]]
];
[...entries.flat(x)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ], [ 'd', 4 ], [ 'e', 5 ] ]

[...entries.flat(x, 1)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ], [ 'de', [ [Array], [Array] ] ] ]

[...entries.flat(x, 2)];
// [
//   [ 'a', 1 ],
//   [ 'b', 2 ],
//   [ 'c', 3 ],
//   [ 'd', 4 ],
//   [ 'e', [ [Array] ] ]
// ]
```

### references

- [Array.prototype.flat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)
- [_.flattenDeep: lodash](https://lodash.com/docs/4.17.15#flattenDeep)
- [_.flattenDepth: lodash](https://lodash.com/docs/4.17.15#flattenDepth)
- [Array.flatten: sugarjs](https://sugarjs.com/docs/#/Array/flatten)

[:running:]: https://npm.runkit.com/@extra-entries/flat
[:package:]: https://www.npmjs.com/package/@extra-entries/flat
[:moon:]: https://www.npmjs.com/package/@extra-entries/flat.min
[:ledger:]: https://unpkg.com/@extra-entries/flat/
[flat]: https://github.com/nodef/extra-entries/wiki/flat
[flatMap]: https://github.com/nodef/extra-entries/wiki/flatMap
[:vhs:]: https://asciinema.org/a/340674
[:running:]: https://npm.runkit.com/@extra-lists/flat
[:package:]: https://www.npmjs.com/package/@extra-lists/flat
[:moon:]: https://www.npmjs.com/package/@extra-lists/flat.min
[:ledger:]: https://unpkg.com/@extra-lists/flat/
