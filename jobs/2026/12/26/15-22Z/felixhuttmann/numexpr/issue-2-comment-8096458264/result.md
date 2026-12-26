# Result of job `1798298556-5693271c667f`

- finished by: worker
- estimated LLM cost: $0.16
- tokens: 22859 in / 4505 out / 272147 cache-read
- compute: 3 min, $0.01 at on-demand list prices
- proxy VMs: 1, sandbox VMs lost: 0
- attested proxy: `gcp-shielded-vtpm pcr4=91a08d02368e34ddbe79eaaab5bc8808ed3d83ade145e38db333864bd4450c26`
- attested sandbox: `gcp-shielded-vtpm pcr4=91a08d02368e34ddbe79eaaab5bc8808ed3d83ade145e38db333864bd4450c26`

## Summary

Updated published advisory GHSA-qx6q-xj35-38gh to explain the affected Git tags and PyPI package history. Kept the source range v2.8.5 through v2.14.2 with v2.14.3 as the fix. Verified production PyPI lists only fixed ellmender-numexpr 2.14.3, both TestPyPI prerelease source archives contain the fixed compiler, and the PyPI audit feed reports no vulnerabilities for 2.14.3. Kept the advisory scoped to source releases because there is no affected ellmender-numexpr distribution release. Verified the public advisory and posted the result in https://github.com/ellmender/numexpr/issues/2#issuecomment-8096518738.
