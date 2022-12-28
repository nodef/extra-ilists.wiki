Find values passing a test.

> Alternatives: [find], [findAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
function findAll(x, ft)
// x:  ilists
// ft: test function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3,  4]];
[...xilists.findAll(x, v => v % 2 === 0)];
// → [ 2, 4 ]                      ^                   ^

[...xilists.findAll(x, v => v % 8 === 0)];
// → []
```

<br>
<br>


## References

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [Array.find: sugarjs](https://sugarjs.com/docs/#/Array/find)


[find]: https://github.com/nodef/extra-ilists/wiki/find
[findAll]: https://github.com/nodef/extra-ilists/wiki/findAll
[search]: https://github.com/nodef/extra-ilists/wiki/search
[searchValue]: https://github.com/nodef/extra-ilists/wiki/searchValue
