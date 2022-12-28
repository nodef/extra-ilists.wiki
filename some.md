Check if any value satisfies a test.

> Similar: [some], [every].

<br>

```javascript
function some(x, ft)
// x:  ilists
// ft: test function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
xilists.some(x, v => v > 10);
// → false

xilists.some(x, v => v < 0);
// → true
```

<br>
<br>


## References

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)
- [Array.some: sugarjs](https://sugarjs.com/docs/#/Array/some)


[some]: https://github.com/nodef/extra-ilists/wiki/some
[every]: https://github.com/nodef/extra-ilists/wiki/every
