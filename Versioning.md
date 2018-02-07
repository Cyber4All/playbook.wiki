## Guidelines
* All packages being published to npm must follow [Semantic Versioning (semver)](https://semver.org/)
* Applications _should_ follow semver for organizational consistency, but product owners make the final decision on versioning strategies
  - If semver is not used, a detailed versioning strategy must be provided in its place

## Pre-releases
A [pre-release](https://semver.org/#spec-item-9) can be very useful when developing applications. Semantic Versioning does not specify any pattern for the pre-release. Therefore, to better coordinate versioning within the organization, a suggested pattern for pre-releases is described as follows.

```
[VERSION_NUMBER]-[TYPE].[MINOR].[PATCH]
```

Where,

`VERSION_NUMBER` corresponds to the semver compliant version number of a release

`TYPE` corresponds to the classification of the pre-release (alpha, beta, rc)

`MINOR` corresponds to the minor version of the pre-release type and inherits standards from [semver's minor spec](https://semver.org/#spec-item-7)

`PATCH` corresponds to the patch version of the pre-release type and inherits standards from [semver's patch spec](https://semver.org/#spec-item-6)