Breaks lists into chunks of given size. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
lists.chunk(x, [n], [s]);
// x: lists
// n: chunk size (1)
// s: chunk step (n)
```

```javascript
const entries = require('extra-entries');

var x = [
  ['a', 1], ['b', 2], ['c', 3], ['d', 4],
  ['e', 5], ['f', 6], ['g', 7], ['h', 8]
];
entries.chunk(x, 3).map(x => [...x]);
// [
//   [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ] ],
//   [ [ 'd', 4 ], [ 'e', 5 ], [ 'f', 6 ] ],
//   [ [ 'g', 7 ], [ 'h', 8 ] ]
// ]

entries.chunk(x, 2, 3).map(x => [...x]);
// [
//   [ [ 'a', 1 ], [ 'b', 2 ] ],
//   [ [ 'd', 4 ], [ 'e', 5 ] ],
//   [ [ 'g', 7 ], [ 'h', 8 ] ]
// ]

entries.chunk(x, 4, 3).map(x => [...x]);
// [
//   [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ], [ 'd', 4 ] ],
//   [ [ 'd', 4 ], [ 'e', 5 ], [ 'f', 6 ], [ 'g', 7 ] ],
//   [ [ 'g', 7 ], [ 'h', 8 ] ]
// ]
```

### references

- [List-Extra.groupsOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupsOf)
- [iterable_chunk: PHP](https://www.php.net/manual/en/function.iterable-chunk.php)
- [array_chunk: PHP](https://www.php.net/manual/en/function.array-chunk.php)
- [str_split: PHP](https://www.php.net/manual/en/function.str-split.php)
- [numpy.split: Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)
- [_.chunk: lodash](https://lodash.com/docs/4.17.15#chunk)
- [Array.inGroupsOf: sugarjs](https://sugarjs.com/docs/#/Array/inGroupsOf)
- [Array.inGroups: sugarjs](https://sugarjs.com/docs/#/Array/inGroups)
- [even-chunks: @addaleax](https://www.npmjs.com/package/even-chunks)
- [chunk: @ryancole](https://www.npmjs.com/package/chunk)
- [iterable.chunk: @zhiyelee](https://www.npmjs.com/package/iterable.chunk)
- [chunk-iterable: @haio](https://www.npmjs.com/package/chunk-iterable)

[:running:]: https://npm.runkit.com/@extra-entries/chunk
[:package:]: https://www.npmjs.com/package/@extra-entries/chunk
[:moon:]: https://www.npmjs.com/package/@extra-entries/chunk.min
[:ledger:]: https://unpkg.com/@extra-entries/chunk/
[:vhs:]: https://asciinema.org/a/340342
[:running:]: https://npm.runkit.com/@extra-lists/chunk
[:package:]: https://www.npmjs.com/package/@extra-lists/chunk
[:moon:]: https://www.npmjs.com/package/@extra-lists/chunk.min
[:ledger:]: https://unpkg.com/@extra-lists/chunk/
