Pick an arbitrary key.

> Similar: [randomKey], [keys], [has].

<br>

```javascript
function randomKey(x, fr)
// x:  ilists
// fr: random number generator ([0, 1))
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
xilists.randomKey(x);
// → 'c'

xilists.randomKey(x);
// → 'b'
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomKey]: https://github.com/nodef/extra-ilists/wiki/randomKey
[keys]: https://github.com/nodef/extra-ilists/wiki/keys
[has]: https://github.com/nodef/extra-ilists/wiki/has
