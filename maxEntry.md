Find largest entry.

> Similar: [min], [max], [range].

<br>

```javascript
function maxEntry(x, fc, fm)
// x:  ilists
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
xilists.maxEntry(x);
// → [ 'b', 2 ]

xilists.maxEntry(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 'd', -4 ]

xilists.maxEntry(x, null, v => Math.abs(v));
// → [ 'd', -4 ]
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)


[min]: https://github.com/nodef/extra-ilists/wiki/min
[max]: https://github.com/nodef/extra-ilists/wiki/max
[range]: https://github.com/nodef/extra-ilists/wiki/range
