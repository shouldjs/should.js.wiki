# Changes for 6.x

1. .containDeep* does not check substrings anymore.

# Changes for 5.x

1. Old .eql implementation (that one used by node/iojs assert) and according `should.config` flag removed.

  If you did some strange staff like comparing '19' and 19 use previous versions (or create Assertion#eql implementation that use old implementation - i do not think that i should spend time to allow users to shoot themselves in legs)

2. Nested errors messages changed. If you do not make any tests that uses messages for assertions you are ok.

3. Assertion#params#obj should be renamed to Assertion#params#actual (old one still accepted, but will be removed in 6.x)

4. 

# Changes for 4.x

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