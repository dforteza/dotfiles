# dotfiles

My personal dotfiles for Ubuntu 24.04.

## Contents

| File | Description |
|------|-------------|
| `.zshrc` | Zsh config with Oh My Zsh + Powerlevel10k |
| `.p10k.zsh` | Powerlevel10k theme config |
| `gnome-terminal.dconf` | GNOME Terminal profile: Tokyo Night colors, 15% transparency, JetBrainsMono Nerd Font |
| `keybindings.json` | VSCode keybindings |
| `tasks.json` | VSCode tasks |

## Install

Clone the repo:

```sh
git clone git@github.com:dforteza/dotfiles.git ~/dotfiles
```

Link the Zsh config:

```sh
ln -s ~/dotfiles/.zshrc ~/.zshrc
ln -s ~/dotfiles/.p10k.zsh ~/.p10k.zsh
```

Load the GNOME Terminal profile into the default profile:

```sh
PROFILE=$(gsettings get org.gnome.Terminal.ProfilesList default | tr -d "'")
dconf load /org/gnome/terminal/legacy/profiles:/:$PROFILE/ < ~/dotfiles/gnome-terminal.dconf
```

Save changes made to the terminal profile back into the repo:

```sh
PROFILE=$(gsettings get org.gnome.Terminal.ProfilesList default | tr -d "'")
dconf dump /org/gnome/terminal/legacy/profiles:/:$PROFILE/ > ~/dotfiles/gnome-terminal.dconf
```
