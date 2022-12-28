Pick an arbitrary value.

> Similar: [randomValue], [values], [hasValue].

<br>

```javascript
function randomValue(x, fr)
// x:  ilists
// fr: random number generator ([0, 1))
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
xilists.randomValue(x);
// → 3

xilists.randomValue(x);
// → 2
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomValue]: https://github.com/nodef/extra-ilists/wiki/randomValue
[values]: https://github.com/nodef/extra-ilists/wiki/values
[hasValue]: https://github.com/nodef/extra-ilists/wiki/hasValue
