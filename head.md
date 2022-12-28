Get first entry from ilists (default order).

> Similar: [head], [tail].

<br>

```javascript
function head(x, ed)
// x:  ilists
// ed: default entry
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
xilists.head(x);
// → [ 'a', 1 ]

var x = [[], []];
xilists.head(x, ['', -1]);
// → [ '', -1 ]
```

<br>
<br>


## References

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)
- [_.head: lodash](https://lodash.com/docs/4.17.15#head)
- [Array.first: sugarjs](https://sugarjs.com/docs/#/Array/first)


[head]: https://github.com/nodef/extra-ilists/wiki/head
[tail]: https://github.com/nodef/extra-ilists/wiki/tail
