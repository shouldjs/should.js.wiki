IE9
===

1. Some problems in boxing numeric integer values:

```
(100).should.obj === 100 // false 
```
see [SO](http://stackoverflow.com/questions/7854948/strange-getter-behaviour-in-ie9-when-accessing-property-of-number-prototype)

As only possible workaround for this - use `should` as function, instead of object getter.

```
should(100).equal(100);
```