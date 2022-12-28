Find largest value.

> Similar: [min], [max], [range].

<br>

```javascript
function max(x, fc, fm)
// x:  ilists
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
xilists.max(x);
// → 2

xilists.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// → -4

xilists.max(x, null, v => Math.abs(v));
// → -4
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)


[min]: https://github.com/nodef/extra-ilists/wiki/min
[max]: https://github.com/nodef/extra-ilists/wiki/max
[range]: https://github.com/nodef/extra-ilists/wiki/range
