1. Http and jq assertions moved to separate repositories. This repo only contains assertions for should.js core that works nice in both browser and node.js.

 See [organization repositories](https://github.com/shouldjs).

 [`should-http`](https://github.com/shouldjs/http) now contain all http assertions, like:

 - `.status(code)`
 - `.json`
 - `.header(name[, value])`
 - `.html`

2. Removed `.include` and `.includeEql` as it old, obsoleted and can be easy replaced with other assertions.

 Generally you can replace `.include` and `.includeEql` with `.containEql`. 

3. `.containDeep` now does not check for array order. For old behaviour use `.containDeepOrdered`.