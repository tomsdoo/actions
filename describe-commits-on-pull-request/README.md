# tomsdoo/actions/describe-commits-on-pull-request

example
``` yaml
name: describe commits on pull request
on:
  pull_request:

jobs:
  describe-commits-on-pr:
    runs-on: ubuntu-latest
    steps:
      - uses: tomsdoo/actions/describe-commits-on-pull-request
        with:
          pr-number: ${{ github.event.pull_request.number }}
```

``` yaml
name: describe commits on pull request
on:
  workflow_dispatch:
    inputs:
      pr-number:
        description: PR number
        required: true
        type: string

jobs:
  describe-commits-on-pr:
    runs-on: ubuntu-latest
    steps:
      - uses: tomsdoo/actions/describe-commits-on-pull-request
        with:
          pr-number: ${{ github.event.inputs.pr-number }}
```
