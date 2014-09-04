1. Split to cases of usage:
```
var should = require('should');

var obj = {};

//first
should(obj);

//second
obj.should;
```

For first case we should not auto unwrap primitive wrappers (Number, Boolean, String), because yes they exists, but they are not primitives - i am expecting user understand what is it.

For second case we should avoid auto extending prototype. For easy we can add module that will automatically extend prototype like `should-proto`. In that case replacing `should` with `should-proto` will return old behaviour. Or in opposite we can module that will contain `should` without extending prototype - in that case nobody will be affected.

2. Need finally robust deep equal function.

For thoughts i can see `jseq`, but i need first of all support of node buffer, harmony symbol and if possible browser types (nodes, buffers and arrays).