---
layout: page
title: "RC-Files"
description: "Tips for keeping your shell and editor settings in Git."
permalink: /rc-files
---

I keep my shell and editor settings in Git, so a new machine feels like home in a few minutes. Your mileage may vary.

## Start your own

1. Put your config files, such as `.zshrc`, `.vimrc`, and `.tmux.conf`, in a Git repository.
2. Add a small script that links them into your home directory.
3. Clone the repository and run the script on each new machine.

**Never commit secrets.** Keep tokens and private hostnames in a separate file that Git ignores.

## Useful for Vim

- [awesome-vim](https://github.com/akrawchyk/awesome-vim): a list of plugins and themes
- [vim-plug](https://github.com/junegunn/vim-plug): a small plugin manager

As always, read any script or config you find on the internet before you run it, mine included.
