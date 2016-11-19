We use [cram](https://bitheap.org/cram/) for functional-like testing. This ensures we won't unexpectedly introduce bugs or generate regressions.

Our tests run in [Travis](https://travis-ci.org/zsh-users/antigen) for every Pull Request.

### Requirements

Install Python and `pip`:

    apt-get install python-pip
    # dnf install python-pip

### Install cram

    pip install cram==0.6.*

### Running tests

When developing new features or fixing bugs your most common workflow would be:

    make build
    make tests PYENV=

You can use a filewatcher to streamline your work.

You can also customize the shell you want your tests to run with:

    make tests PYENV= ZSH=/usr/local/bin/zsh-5.2