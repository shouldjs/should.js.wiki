1. Http and jq assertions moved to separate repositories. This repo only contain assertions for should.js core that works nice in both browser and node.js.

2. Removed `.include` and `.includeEql` as it old, obsoleted and can be easy replaces with other assertions.

3. `.containDeep` now do not check array order. For old behaviour use `.containDeepOrdered`.