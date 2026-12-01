# Attribution

## K-Dense skill content

This standalone Kimi plugin incorporates the `astropy` skill and references from Scientific Agent Skills.

- Upstream repository: https://github.com/K-Dense-AI/scientific-agent-skills
- Upstream directory: `skills/astropy`
- Exact source commit: `4c84072e38c381581b8217a314211d24cc20a4d3`
- Commit-specific source: https://github.com/K-Dense-AI/scientific-agent-skills/tree/4c84072e38c381581b8217a314211d24cc20a4d3/skills/astropy
- Skill content copyright: Copyright (c) 2025 K-Dense Inc.
- Skill content license: MIT. The complete license text is included in `LICENSE`.

Standalone Kimi packaging and porting changes are by WestSen2. The port removes automatic installation guidance and makes network, remote-data, and IERS behavior explicit and optional while retaining the scientific validation guidance.

## Underlying Astropy library

Astropy is a separate project available at https://github.com/astropy/astropy and is licensed under the BSD 3-Clause License. Its license applies to the Astropy dependency, not as a replacement for the K-Dense copyright and MIT license notice above.

No Astropy source code, binary, dependency package, IERS download, or observational dataset is vendored in this plugin. Users must obtain and install Astropy and any optional integrations separately under their respective licenses.
