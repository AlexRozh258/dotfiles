# WSL Dotfiles Configuration

This repository contains my personal configuration files (dotfiles) for the WSL environment. 

## Plugins

To improve productivity and workflow efficiency, I have integrated the following Zsh plugins:

* **git**: Provides a massive set of aliases for common Git commands (e.g., `gst` for `git status`), significantly speeding up version control tasks.
* **zsh-autosuggestions**: Suggests commands based on your shell history. This solves the problem of re-typing long paths or complex commands.
* **zsh-syntax-highlighting**: Provides feedback by highlighting commands. It helps catch typos and syntax errors before you press Enter.
* **sudo**: Allows you to add `sudo` to the beginning of a command by pressing `Esc` twice.
* **z**: To navigate your filesystem. It tracks your most visited directories and allows you to "jump" to them with a single command.

## Setup

On a clean profile:

### 1. Install Prerequisites
Ensure you have Zsh and Git installed:
```bash
sudo apt update
sudo apt install zsh git stow -y