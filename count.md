Counts values which satisfy a test.
[:package:](https://www.npmjs.com/package/@extra-lists/count)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/count)
[:vhs:](https://asciinema.org/a/340748)
[:moon:](https://www.npmjs.com/package/@extra-lists/count.min)
[:scroll:](https://unpkg.com/@extra-lists/count/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [count], [countAs].

<br>

```javascript
lists.count(x, ft);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd', 'e'], [1, 1, 2, 2, 4]];
lists.count(x, v => v % 2 === 1);
// 2

lists.count(x, v => v % 2 === 0);
// 3
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [Array.count: sugarjs](https://sugarjs.com/docs/#/Array/count)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[count]: https://github.com/nodef/extra-lists/wiki/count
[countAs]: https://github.com/nodef/extra-lists/wiki/countAs
