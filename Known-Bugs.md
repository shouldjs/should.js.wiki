IE9
===
Even if ie9 should support es5 it has some strange bug with boxing numeric integer values:

```
(100).should.obj === 100 // false 
```
see [SO](http://stackoverflow.com/questions/7854948/strange-getter-behaviour-in-ie9-when-accessing-property-of-number-prototype)

As only possible workaround for this - use `should` as function, instead of object getter.

```
Should(100).equal(100);
```
