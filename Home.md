The ABLATE development wiki is a source for user provided notes, hints, and workarounds for building and using ABLATE.  Information contained in this wiki is not part of the main [documentation](https://ubchrest.github.io/ablate/) and is not included in PRs.  The main development documentation includes details and directions specific that that version of ABLATE and should be relatively timeless.  The wiki development notes is for temporary development notes and OS specific issues.

Links:
* [ABLATE Documentation ](https://ubchrest.github.io/ablate/)
* [Open Issues](https://github.com/UBCHREST/ablate/issues)
* [Local Development Notes](Local-Development-Notes)
* [CCR Development Notes](CCR-Development-Notes)

### 2021/07/05 PETSc Branch
There is currently an incompatibility between the main PETSc branch and ABLATE.  For now you must checkout the the release branch of PETSc before configuring/building.

```bash
git checkout release
```
