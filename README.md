# Dotfiles

The old dotfiles setup is retired and remains available in Git history.
This repository now contains [amitse/skills](https://github.com/amitse/skills) as a Git submodule at `skills/`.

To clone this repository with the skills included:

```sh
git clone --recurse-submodules https://github.com/amitse/dotfiles.git
```

If you already have a clone, run this after pulling the cleanup:

```sh
git submodule update --init --recursive
```
