Finds key of an entry passing a test.

> Alternatives: [search], [searchAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
function search(x, ft)
// x:  ilists
// ft: test function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 2]];
xilists.search(x, v => v === 2);
// → 'b'                       ^

xilists.search(x, v => v === 4);
// → undefined
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[search]: https://github.com/nodef/extra-ilists/wiki/search
[searchAll]: https://github.com/nodef/extra-ilists/wiki/searchAll
[find]: https://github.com/nodef/extra-ilists/wiki/find
[searchValue]: https://github.com/nodef/extra-ilists/wiki/searchValue
