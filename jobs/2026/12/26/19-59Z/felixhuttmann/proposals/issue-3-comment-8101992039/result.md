# Result of job `1798315197-7bcfb48ea9a1`

- finished by: worker
- estimated LLM cost: $0.25
- tokens: 28552 in / 5177 out / 589700 cache-read
- compute: 4 min, $0.01 at on-demand list prices
- proxy VMs: 1, sandbox VMs lost: 0
- attested proxy: `gcp-shielded-vtpm pcr4=91a08d02368e34ddbe79eaaab5bc8808ed3d83ade145e38db333864bd4450c26`
- attested sandbox: `gcp-shielded-vtpm pcr4=91a08d02368e34ddbe79eaaab5bc8808ed3d83ade145e38db333864bd4450c26`

## Summary

Replaced the inherited Python 3.8 workflow in ellmender/OpenApiPy via PR #2 (merged at afb6ea67fd55ea956c7864d89dfe5ff9abc9b6a3) and updated MAINTAINING.md. All six installed-wheel SDK test jobs passed on the PR and on main (run 52001241901), covering Python 3.10–3.14 and the protobuf 5.29.6 minimum on Python 3.10. The separate inherited docs publishing workflow failed at Python setup and remains open (run 52001241825). Posted the summary in proposals issue #3 (comment 8102077752).
