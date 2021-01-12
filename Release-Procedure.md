1. run unit tests on macOS (manual)
1. review requirements.txt, update pins as needed
1. `git tag -a vX.Y.Z` on main branch
1. push to GitHub & await CI success
1. fast-forward `release` and `vX.Y` branches to the `vX.Y.Z` tag; push them to GitHub.
1. release to PyPI: `make pypi`
1. create & groom [GitHub Release](https://github.com/chanzuckerberg/miniwdl/releases)
1. conda: merge the automatic PR opened on [miniwdl-feedstock](https://github.com/conda-forge/miniwdl-feedstock), updating dependency versions as needed; double-check the conda-forge build succeeds after merging.
1. double-check [documentation](https://miniwdl.readthedocs.io/en/latest/) auto-updated, or otherwise troubleshoot [Read the Docs](https://readthedocs.org/projects/miniwdl/) build
