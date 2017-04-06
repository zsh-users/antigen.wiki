We use [cram](https://bitheap.org/cram/) for functional-like testing. This ensures we won't unexpectedly introduce bugs or generate regressions.

Our tests run in [Travis](https://travis-ci.org/zsh-users/antigen) for every Pull Request.

### Requirements

For running tests on Docker you'll need Docker installed.

For running tests on local install Python and `pip`:

    apt-get install python-pip
    # dnf install python-pip

    # install cram
    pip install cram==0.6.*

### Running tests

When developing new features or fixing bugs your most common workflow would be:

    make build
    make tests

You can use a filewatcher to streamline your work.
