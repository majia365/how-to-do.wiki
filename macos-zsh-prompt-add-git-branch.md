
macos zsh prompt add git branch
===============================


`vi .zshrc`

basic version

```
#!/bin/zsh

# show git branch
#export PROMPT="%n@%m %1~ %# "
git-branch() {
  git symbolic-ref --short -q HEAD 2> /dev/null
}
git-prompt() {
  local gitbran=`git-branch`
  if [ $gitbran ]; then printf "(%s)" $gitbran; fi
}
setopt prompt_subst
export PROMPT="%n@%m %1~ \$(git-prompt)%# "
```

additional git status display

```
# git prompt
git-branch() {
  git symbolic-ref --quiet --short HEAD 2> /dev/null
}
git-status() {
  local sign=""
  if [ -n "$(git cherry -v 2> /dev/null)" ]; then
    sign="^";
  elif [ -n "$(git diff --cached --name-only 2> /dev/null)" ]; then
    sign="*";
  elif [ -n "$(git ls-files --modified --exclude-standard 2> /dev/null)" ]; then
    sign="!";
  elif [ -n "$(git ls-files --others --exclude-standard 2> /dev/null)" ]; then
    sign="+";
  elif [ -n "$(git ls-files --deleted --exclude-standard 2> /dev/null)" ]; then
    sign="-";
  fi;
  print $sign
}
git-prompt() {
  local gitbran=`git-branch`
  local gitstat=`git-status`
  if [ $gitbran ]; then printf "(%s)%s " $gitbran $gitstat; fi
}
setopt prompt_subst
export _PROMPT=$PROMPT
export PROMPT="%n@%m %1~ \$(git-prompt)%# "
```

ps: bash

`vi .bash_profile`

```
#!/bin/bash

# show git branch
git_branch() {
  git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/(\1)/'
}
export PS1="[\u@\h \W]\$(git_branch)\$ "
```
