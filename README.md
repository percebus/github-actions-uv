# github-actions-uv

[`LICENSE`](./LICENSE) | [`TODO`s](./TODO.md)

Re-usable GitHub actions &amp; workflows for `uv`

- Pull Request
  - [![Pull Request](https://github.com/percebus/github-actions-uv/actions/workflows/pull_request.yml/badge.svg?event=pull_request)](https://github.com/percebus/github-actions-uv/actions/workflows/pull_request.yml)
- any
  - [![prettier](https://github.com/percebus/github-actions-uv/actions/workflows/prettier-check.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/prettier-check.yml)
  - [![.github](https://github.com/percebus/github-actions-uv/actions/workflows/github.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/github.yml)

## GitHub

### Actions

| action                                               | tests                                                                                                                                                                                                                                          |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [setup](./.github/actions/setup)                     | [![Test actions/setup](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__setup.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__setup.yml)                            |
| [`python_install`](./.github/actions/python_install) | [![Test actions/python_install](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__python_install.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__python_install.yml) |
| [`tool_install`](./.github/actions/tool_install)     | [![Test actions/tool_install](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__tool_install.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__tool_install.yml)       |
| [`sync`](./.github/actions/sync)                     | [![Test actions/sync](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__sync.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__sync.yml)                               |
| [`pip_freeze`](./.github/actions/pip_freeze)         | [![Test actions/pip_freeze](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__pip_freeze.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__pip_freeze.yml)             |
| [install](./.github/actions/install)                 | [![Test actions/install](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__install.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__install.yml)                      |

#### Tests

[![Test actions w/ pip(x)](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__with__pipx.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/test_actions__with__pipx.yml)

### Workflows

| workflow                                                                                             | test                                                                                                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`audit`](https://github.com/percebus/github-actions-uv/blob/main/.github/workflows/audit.yml)       | [![Test workflows/audit](https://github.com/percebus/github-actions-uv/actions/workflows/test_workflows__audit.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/test_workflows__audit.yml)       |
| [`run`_{cmd}](https://github.com/percebus/github-actions-uv/blob/main/.github/workflows/run_cmd.yml) | [![Test workflows/run_cmd](https://github.com/percebus/github-actions-uv/actions/workflows/test_workflows__run_cmd.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/test_workflows__run_cmd.yml) |
| [`uv-bump`](https://github.com/percebus/github-actions-uv/blob/main/.github/workflows/bump.yml)      | [![Cron: uv-bump dependencies](https://github.com/percebus/github-actions-uv/actions/workflows/schedule_dependencies.yml/badge.svg)](https://github.com/percebus/github-actions-uv/actions/workflows/schedule_dependencies.yml) |

## Resources

- [Using uv in GitHub Actions](https://docs.astral.sh/uv/guides/integration/github/#setting-up-python)
