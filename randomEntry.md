Pick an arbitrary entry.

> Similar: [randomEntry], [hasEntry].

<br>

```javascript
function randomEntry(x, fr)
// x:  ilists
// fr: random number generator ([0, 1))
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
xilists.randomEntry(x);
// → [ 'c', 3 ]

xilists.randomEntry(x);
// → [ 'b', 2 ]
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomEntry]: https://github.com/nodef/extra-ilists/wiki/randomEntry
[hasEntry]: https://github.com/nodef/extra-ilists/wiki/hasEntry
