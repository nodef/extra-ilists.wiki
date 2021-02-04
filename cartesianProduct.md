Lists cartesian product of lists.
[:package:](https://www.npmjs.com/package/@extra-lists/cartesian-product)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/cartesian-product)
[:vhs:](https://asciinema.org/a/340744)
[:moon:](https://www.npmjs.com/package/@extra-lists/cartesian-product.min)
[:scroll:](https://unpkg.com/@extra-lists/cartesian-product/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [cartesianProduct], [zip].

<br>

```javascript
lists.cartesianProduct(xs, fm);
// xs: lists
// fm: map function (vs, i)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
var y = [['d', 'e'], [10, 20]];
[...lists.cartesianProduct([x, y])].map(a => [[...a[0]], [...a[1]]]);
// [
//   [ [ 'a', 'd' ], [ 1, 10 ] ],
//   [ [ 'a', 'e' ], [ 1, 20 ] ],
//   [ [ 'b', 'd' ], [ 2, 10 ] ],
//   [ [ 'b', 'e' ], [ 2, 20 ] ],
//   [ [ 'c', 'd' ], [ 3, 10 ] ],
//   [ [ 'c', 'e' ], [ 3, 20 ] ]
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

<br>
<br>


## References

- [Data.Set.cartesianProduct: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:cartesianProduct)
- [List-Extra.cartesianProduct: elm](https://package.elm-lang.org/packages/elm-community/list-extra/latest/List-Extra#cartesianProduct)
- [itertools.product: Python](https://docs.python.org/3/library/itertools.html#itertools.product)
- [Guava.Lists: Java](https://guava.dev/releases/23.5-jre/api/docs/com/google/common/collect/Lists.html#cartesianProduct-java.util.List-)
- [fast-cartesian-product: @fisker](https://www.npmjs.com/package/fast-cartesian-product)
- [cartesian-product: @izaakschroeder](https://www.npmjs.com/package/cartesian-product)
- [cartesian: @alexindigo](https://www.npmjs.com/package/cartesian)

[cartesianProduct]: https://github.com/nodef/extra-lists/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-lists/wiki/zip
