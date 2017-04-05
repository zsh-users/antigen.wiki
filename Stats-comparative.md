## Configuration

```
# .zshrc 
source /path/to/antigen.zsh
antigen bundle zsh-users/zsh-history-substring-search
antigen bundle zsh-users/zsh-completions
antigen bundle zsh-users/zsh-syntax-highlighting
antigen apply
```

## Generation script

```
:> stats.log; for i in {1..100}; do { time zsh -ic 'exit'} 2&>> stats.log; done
```

`stats.log` will contain raw `time` output.

## Graphs

![Antigen stats](https://cloud.githubusercontent.com/assets/1857707/24182606/b9c7d01a-0ea1-11e7-8031-6a1446d6bfd3.png)

* Time expressed in seconds
* See [here](https://docs.google.com/spreadsheets/d/1ARbI5_1A6P5JjO2PHluIGJ8xM2Cdi7eHuROFvV8sleY/edit?usp=sharing) for source
