1. review pyproject.toml, update dependency version constraints as needed
1. bump downloader docker image versions in default.cfg, including [occasional rebuild of miniwdl_tools](https://github.com/chanzuckerberg/miniwdl/tree/main/tools_image)
1. test alternate backends: [trigger workflow](https://github.com/chanzuckerberg/miniwdl/actions/workflows/alt_backends.yml) or locally `prove -v tests/{podman,singularity,udocker}.t`
1. manual macOS testing: `pytest -v --tb=short tests`
1. `git tag -a vX.Y.Z` on main branch
1. push to GitHub & await CI success
1. fast-forward `release` and `vX.Y` branches to the `vX.Y.Z` tag; push them to GitHub.
1. release to PyPI: `make pypi`
1. create & groom [GitHub Release](https://github.com/chanzuckerberg/miniwdl/releases)
1. conda: merge the automatic PR opened on [miniwdl-feedstock](https://github.com/conda-forge/miniwdl-feedstock), updating dependency versions as needed; double-check the conda-forge build succeeds after merging.
1. double-check [documentation](https://miniwdl.readthedocs.io/en/latest/) auto-updated, or otherwise troubleshoot [Read the Docs](https://readthedocs.org/projects/miniwdl/) build
1. smoke tests:
   ```
   docker run --rm -it -v /var/run/docker.sock:/var/run/docker.sock -v /tmp:/tmp ubuntu:20.04 \
     bash -c 'apt-get -qq update && apt-get install -y python3-pip && pip3 install miniwdl && miniwdl run_self_test'

   docker run --rm -it -v /var/run/docker.sock:/var/run/docker.sock -v /tmp:/tmp condaforge/miniforge3 \
     bash -c 'conda install -y -c conda-forge miniwdl && miniwdl run_self_test'
   ```