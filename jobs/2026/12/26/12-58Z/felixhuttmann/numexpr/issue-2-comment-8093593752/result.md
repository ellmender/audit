# Result of job `1798289938-4aa41a235e8e`

- finished by: worker
- estimated LLM cost: $0.18
- tokens: 26186 in / 5340 out / 306882 cache-read
- compute: 3 min
- proxy VMs: 1, sandbox VMs lost: 0
- attested proxy: `gcp-shielded-vtpm pcr4=91a08d02368e34ddbe79eaaab5bc8808ed3d83ade145e38db333864bd4450c26`
- attested sandbox: `gcp-shielded-vtpm pcr4=91a08d02368e34ddbe79eaaab5bc8808ed3d83ade145e38db333864bd4450c26`

## Summary

Published GHSA-qx6q-xj35-38gh as High and verified public access. Expanded the affected NumExpr source-tag range to v2.8.5 through v2.14.2, inclusive, with v2.14.3 as the fix. The advisory explains that earlier tags predate sanitization. Verified that production PyPI carries only fixed 2.14.3 and that both TestPyPI prerelease source archives contain the fixed compiler. Posted the outcome on ellmender/numexpr issue #2 (comment 8093659014).
