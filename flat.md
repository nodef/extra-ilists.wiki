Flattens nested lists to given depth.
[:package:](https://www.npmjs.com/package/@extra-lists/flat)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/flat)
[:vhs:](https://asciinema.org/a/340758)
[:moon:](https://www.npmjs.com/package/@extra-lists/flat.min)
[:scroll:](https://unpkg.com/@extra-lists/flat/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [flat], [flatMap].

<br>

```javascript
lists.flat(x, [n], [fm], [ft]);
// x:  nested lists
// n:  maximum depth (-1)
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
lists.flat(x).map(c => [...c]);
// [ [ 'a', 'b', 'c', 'd', 'e' ], [ 1, 2, 3, 3, 5 ] ]

lists.flat(x, 1).map(c => [...c]);
// [ [ 'a', 'b', 'c', 'de' ], [ 1, 2, 3, [ [Array], [Array] ] ] ]

lists.flat(x, 2).map(c => [...c]);
// [ [ 'a', 'b', 'c', 'd', 'e' ], [ 1, 2, 3, 3, [ [Array], [Array] ] ] ]
```

<br>
<br>


## References

- [Array.prototype.flat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)
- [_.flattenDeep: lodash](https://lodash.com/docs/4.17.15#flattenDeep)
- [_.flattenDepth: lodash](https://lodash.com/docs/4.17.15#flattenDepth)
- [Array.flatten: sugarjs](https://sugarjs.com/docs/#/Array/flatten)

[flat]: https://github.com/nodef/extra-lists/wiki/flat
[flatMap]: https://github.com/nodef/extra-lists/wiki/flatMap
