Lists cartesian product of lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [cartesianProduct], [zip].

```javascript
lists.cartesianProduct(xs, fm);
// xs: lists
// fm: map function (vs, i)
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 1], ['b', 2], ['c', 3]];
var x = [[], []];
var y = [['d', 10], ['e', 20]];
[...lists.cartesianProduct([x, y])].map(x => [...x]);
// [
//   [ [ 'a', 1 ], [ 'd', 10 ] ],
//   [ [ 'a', 1 ], [ 'e', 20 ] ],
//   [ [ 'b', 2 ], [ 'd', 10 ] ],
//   [ [ 'b', 2 ], [ 'e', 20 ] ],
//   [ [ 'c', 3 ], [ 'd', 10 ] ],
//   [ [ 'c', 3 ], [ 'e', 20 ] ]
// ]

[...lists.cartesianProduct([x, y], a => lists.max(a))];
// [
//   [ 'd', 10 ],
//   [ 'e', 20 ],
//   [ 'd', 10 ],
//   [ 'e', 20 ],
//   [ 'd', 10 ],
//   [ 'e', 20 ]
// ]
```

### references

- [Data.Set.cartesianProduct: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:cartesianProduct)
- [List-Extra.cartesianProduct: elm](https://package.elm-lang.org/packages/elm-community/list-extra/latest/List-Extra#cartesianProduct)
- [itertools.product: Python](https://docs.python.org/3/library/itertools.html#itertools.product)
- [Guava.Lists: Java](https://guava.dev/releases/23.5-jre/api/docs/com/google/common/collect/Lists.html#cartesianProduct-java.util.List-)
- [fast-cartesian-product: @fisker](https://www.npmjs.com/package/fast-cartesian-product)
- [cartesian-product: @izaakschroeder](https://www.npmjs.com/package/cartesian-product)
- [cartesian: @alexindigo](https://www.npmjs.com/package/cartesian)

[cartesianProduct]: https://github.com/nodef/extra-lists/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-lists/wiki/zip
[:vhs:]: https://asciinema.org/a/340340
[:running:]: https://npm.runkit.com/@extra-lists/cartesian-product
[:package:]: https://www.npmjs.com/package/@extra-lists/cartesian-product
[:moon:]: https://www.npmjs.com/package/@extra-lists/cartesian-product.min
[:ledger:]: https://unpkg.com/@extra-lists/cartesian-product/
