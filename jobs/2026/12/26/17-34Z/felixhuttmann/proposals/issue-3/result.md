# Result of job `1798306471-69dc1da08522`

- finished by: worker
- estimated LLM cost: $0.93
- tokens: 51412 in / 16122 out / 2917190 cache-read
- compute: 9 min, $0.03 at on-demand list prices
- proxy VMs: 1, sandbox VMs lost: 0
- attested proxy: `gcp-shielded-vtpm pcr4=91a08d02368e34ddbe79eaaab5bc8808ed3d83ade145e38db333864bd4450c26`
- attested sandbox: `gcp-shielded-vtpm pcr4=91a08d02368e34ddbe79eaaab5bc8808ed3d83ade145e38db333864bd4450c26`

## Summary

Forked spotware/OpenApiPy (MIT) into ellmender/OpenApiPy, adapted upstream PR #44 with patched dependency floors, and merged fork PR #1. Tagged and published ellmender-openapipy 0.9.4 to production PyPI. Both published artifacts were retrieved and verified, and the PyPI wheel passed the offline SDK tests. Python 3.10–3.14 and protobuf 5–7 passed local tests. pip-audit found no known vulnerabilities in the lockfile and tested resolutions. The GitHub App lacked permission to edit the inherited Python 3.8 workflow. A live cTrader session remains untested. Posted the summary in proposals issue #3 at https://github.com/ellmender/proposals/issues/3#issuecomment-8099304109.
