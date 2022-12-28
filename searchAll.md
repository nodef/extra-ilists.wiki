Find keys of entries passing a test.

> Alternatives: [search], [searchAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
function searchAll(x, ft)
// x:  ilists
// ft: test function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, -2]];
[...xilists.searchAll(x, v => v === 2)];
// → [ 'b' ]           ^

[...xilists.searchAll(x, v => Math.abs(v) === 2)];
// → [ 'b', 'd' ]      ^                   ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[search]: https://github.com/nodef/extra-ilists/wiki/search
[searchAll]: https://github.com/nodef/extra-ilists/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-ilists/wiki/searchValue
