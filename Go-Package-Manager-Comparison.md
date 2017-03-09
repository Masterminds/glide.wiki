There are numerous package dependency managers in the Go ecosystem. How do you choose the one to use? How do they compare?

This table looks at features across several of the popular ones to see how they compare.

| |Glide|GB|Godep|Govendor|
|:----------------|:-------|:-------|:------|:------|
|Semantic Versions|&#x2713;|&#x2713;|&#x2715;|&#x2713;|
|Semantic Version Ranges|&#x2713;|&#x2715;|&#x2715;|&#x2715;|
|Resolves dependency trees including versions|&#x2713;|&#x2715;|&#x2715;|&#x2715;|
|Uses common range syntax (similar to PHP, JavaScript, etc)|&#x2713;|&#x2715;|&#x2715;|&#x2715;|
|Tries to import from other package managers|&#x2713;|&#x2715;|&#x2715;|&#x2715;|
|Copies from the `GOPATH`*|&#x2715;|&#x2715;|&#x2713;|&#x2713;|
|Works with the `go` toolchain|&#x2713;|&#x2715;|&#x2713;|&#x2713;|
|Locks for reproducible builds|&#x2713;|&#x2713;|&#x2713;|&#x2713;|
|Allows package/version checked into VCS or installed on demand|&#x2713;|&#x2713;|&#x2715;|&#x2713;|
|Aliased repos (e.g., using forks)|&#x2713;|&#x2715;|&#x2715;|&#x2713;|
|Plugin extensibility model|&#x2713;|&#x2713;|&#x2715;|&#x2715;|
|Supports deleting unused repos for cleanup (opt-in)|&#x2713;|&#x2715;|&#x2715;|&#x2713;|


\* Glide keeps the imports separate from the `GOPATH` so there's no accidental changes there that could cascade into applications using the package.

_Obvious disclosure, this is on the Glide project so take that into account._

_Note, if there is something inaccurate in this table let's fix it. The goal is to be accurate, mistakes happen, and projects add features._