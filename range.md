Find smallest and largest values.

> Similar: [min], [max], [range].

<br>

```javascript
function range(x, fc, fm)
// x:  ilists
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
xilists.range(x);
// → [ -4, 2 ]

xilists.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, -4 ]

xilists.range(x, null, v => Math.abs(v));
// → [ 1, -4 ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)


[min]: https://github.com/nodef/extra-ilists/wiki/min
[max]: https://github.com/nodef/extra-ilists/wiki/max
[range]: https://github.com/nodef/extra-ilists/wiki/range
