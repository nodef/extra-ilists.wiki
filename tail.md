Get ilists without its first entry (default order).

> Similar: [head], [tail].

<br>

```javascript
function tail(x)
// x: ilists
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
xilists.tail(x).map(c => [...c]);
// → [ [ 'b', 'c' ], [ 2, 3 ] ]

var x = [['a'], [1]];
xilists.tail(x).map(c => [...c]);
// → [ [], [] ]
```

<br>
<br>


## References

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)


[head]: https://github.com/nodef/extra-ilists/wiki/head
[tail]: https://github.com/nodef/extra-ilists/wiki/tail
