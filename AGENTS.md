# dockerized-norlab-project-mock

## Description

This repository is a mock superproject used for development and testing of DNA workflows by
`dockerized-norlab`, `dockerized-norlab-project`, `norlab-shell-script-tools` and
`norlab-build-system`.

## Layout

- `.dockerized_norlab/` contains the DNA configuration for this project.
- `src/` contains example Python applications.
- `tests/` contains the Python tests run in the DNA container.

## Terminology

- **DNA**: _Dockerized-NorLab project application_, used to build and run this project's containers.
- **DN**: _Dockerized-NorLab_, the image builder used by DNA.

## Branches and commits

- Bleeding edge: `dev`
- Release: `main`
- Pre-release: none

## YouTrack

- Project key: `NMO`
- Execution-start state: `In Progress`
- Review state: `To Review`

## How to run tests

```shell
# Full Python test suite
dna exec -- bash -c 'cd "$DN_PROJECT_PATH/src" && python -m pytest --rootdir "$DN_PROJECT_PATH/tests" "$DN_PROJECT_PATH/tests/test_dna_example" -q'
# One test file
dna exec -- bash -c 'cd "$DN_PROJECT_PATH/src" && python -m pytest --rootdir "$DN_PROJECT_PATH/tests" "$DN_PROJECT_PATH/tests/test_dna_example/test_python_interpreter_has_ros.py" -q'
```