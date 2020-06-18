Flattens nested lists, using map function. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [flat], [flatMap].

```javascript
lists.flatMap(x, [fm], [ft]);
// x:  nested lists
// fm: map function (v, k, x)
// ft: test function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['ab', 'cde'], [
  [['a', 'b'], [1, 2]],
  [['c', 'de'], [
    3,
    [['d', 'e'], [
      3,
      [['e'], [
        5
      ]]
    ]]
  ]]
]];
[...lists.flatMap(x)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ], [ 'de', [ [Array], [Array] ] ] ]

[...lists.flatMap(x, v => lists.flat(v, 1))];
// [
//   [ 'a', 1 ],
//   [ 'b', 2 ],
//   [ 'c', 3 ],
//   [ 'd', 4 ],
//   [ 'e', [ [Array] ] ]
// ]

[...lists.flatMap(x, v => lists.flat(v))];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ], [ 'd', 4 ], [ 'e', 5 ] ]
```

### references

- [Array.prototype.flat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)
- [_.flattenDeep: lodash](https://lodash.com/docs/4.17.15#flattenDeep)
- [_.flattenDepth: lodash](https://lodash.com/docs/4.17.15#flattenDepth)
- [Array.flatten: sugarjs](https://sugarjs.com/docs/#/Array/flatten)

[flat]: https://github.com/nodef/extra-lists/wiki/flat
[flatMap]: https://github.com/nodef/extra-lists/wiki/flatMap
[:vhs:]: https://asciinema.org/a/340675
[:running:]: https://npm.runkit.com/@extra-lists/flat-map
[:package:]: https://www.npmjs.com/package/@extra-lists/flat-map
[:moon:]: https://www.npmjs.com/package/@extra-lists/flat-map.min
[:ledger:]: https://unpkg.com/@extra-lists/flat-map/
