# tomsdoo/private-actions/ensure-pull-request

example
``` yaml
name: ensure a pull request
on:
  workflow_dispatch:
    inputs:
      base-branch:
        required: true
        default: main
        type: choice
        options:
          - main
      head-branch:
        required: true
        type: string

jobs:
  ensure-pull-request:
    runs-on: ubuntu-latest
    steps:
      - uses: tomsdoo/actions/create-pull-request@main
        with:
          base-branch: ${{ github.event.inputs.base-branch }}
          head-branch: ${{ github.event.inputs.head-branch }}
          title: title of pull request
          summary: summary line
```
