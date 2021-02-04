Finds key of first entry not passing a test.
[:package:](https://www.npmjs.com/package/@extra-lists/scan-until)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/scan-until)
[:vhs:](https://asciinema.org/a/340789)
[:moon:](https://www.npmjs.com/package/@extra-lists/scan-until.min)
[:scroll:](https://unpkg.com/@extra-lists/scan-until/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [scanWhile], [scanUntil].

<br>

```javascript
lists.scanUntil(x, ft);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 2]];
lists.scanUntil(x, v => v % 2 === 0);
// 'b'                       ^

lists.scanUntil(x, v => v % 8 === 0);
// undefined
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[scanWhile]: https://github.com/nodef/extra-lists/wiki/scanWhile
[scanUntil]: https://github.com/nodef/extra-lists/wiki/scanUntil
