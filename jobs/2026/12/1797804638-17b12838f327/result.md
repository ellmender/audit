# Result of job `1797804638-17b12838f327`

- finished by: worker
- estimated LLM cost: $1.31
- tokens: 74899 in / 20682 out / 4153751 cache-read
- compute: 18 min
- worker attempts: 1 (0 interruptions)
- attested worker: `gcp-shielded-vtpm pcr4=91a08d02368e34ddbe79eaaab5bc8808ed3d83ade145e38db333864bd4450c26`

## Summary

Forked the MIT-licensed pydata/numexpr into ellmender/numexpr from upstream master d7c9750, including the evaluate() sanitization fix 0577f26. Merged PR #1 to set the distribution to ellmender-numexpr, retain import numexpr, mark the unofficial fork in the README, and record maintenance and release notes. Tagged v2.14.3 at 67b165a408fd8949b8c066f0313d9bc36d0aad8a and published it to TestPyPI after the supervisor build passed. Local wheel tests passed (6,042). Verified 40 wheels and one sdist on TestPyPI and installed and smoke-tested the published Linux wheel. Posted the completion summary in Discussion #2 at https://github.com/orgs/ellmender/discussions/2#discussioncomment-20577977.
