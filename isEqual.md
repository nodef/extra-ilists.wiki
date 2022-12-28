Check if two ilists are equal.

> Similar: [compare], [isEqual].

<br>

```javascript
function isEqual(x, y, fc, fm)
// x:  ilists
// y:  another ilists
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b'], [1, 2]];
var y = [['a', 'b'], [1, 2]];
xilists.isEqual(x, y);
// → true

var y = [['a', 'b'], [11, 12]];
xilists.isEqual(x, y);
// → false

xilists.isEqual(x, y, (a, b) => (a % 10) - (b % 10));
// → true

xilists.isEqual(x, y, null, v => v % 10);
// → true
```

<br>
<br>


## References

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)


[compare]: https://github.com/nodef/extra-ilists/wiki/compare
[isEqual]: https://github.com/nodef/extra-ilists/wiki/isEqual
