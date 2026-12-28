# dotfiles

Personal configuration setup: editor, terminal, and git aliases. This repo documents the setup so a new machine can be configured the same way in minutes. No secrets, tokens, or private keys belong here.

## Layout

```text
~/dotfiles/
  .gitconfig        # git aliases and defaults
  .bashrc           # shell prompt, aliases, PATH
  .vimrc            # editor settings
  vscode/
    settings.json   # VS Code editor settings
  install.sh        # symlink the files above into $HOME
```

## Git aliases (`.gitconfig`)

```ini
[alias]
    st = status -sb
    co = checkout
    br = branch -vv
    lg = log --oneline --graph --decorate -20
    undo = reset --soft HEAD~1
[core]
    editor = code --wait
[init]
    defaultBranch = main
[pull]
    rebase = true
```

## Terminal (`.bashrc`)

```bash
export EDITOR=vim
export HISTCONTROL=ignoredups:erasedups
alias ll='ls -la'
alias gs='git status -sb'
alias ..='cd ..'
# Short prompt: user@host directory $
export PS1='\u@\h \w \$ '
```

## Editor

- VS Code: 2-space indent for web files, 4 for Python; format on save; trim trailing whitespace.
- Vim fallback settings:

```vim
set number relativenumber
set expandtab tabstop=4 shiftwidth=4
set ignorecase smartcase
set clipboard=unnamedplus
```

## Installing on a new machine

```bash
git clone https://github.com/spetersonue-arch/dotfiles.git ~/dotfiles
cd ~/dotfiles
# Review install.sh first, then run it to create symlinks (back up existing files).
```

## Rules

- Never commit API keys, passwords, SSH private keys, or machine-specific paths.
- Keep a `~/.gitconfig.local` / `~/.bashrc.local` for per-machine values, excluded from git.
