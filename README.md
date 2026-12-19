# My dotfiles

Managed with [GNU Stow](https://www.gnu.org/software/stow/). Each top-level folder is a
stow package that mirrors the layout of `$HOME`:

| Package     | Links                       |
|-------------|-----------------------------|
| `zsh`       | `~/.zshrc`                  |
| `p10k`      | `~/.p10k.zsh`               |
| `kitty`     | `~/.config/kitty/`          |
| `tmux`      | `~/.config/tmux/`           |
| `alacritty` | `~/.config/alacritty/`      |
| `herdr`     | `~/.config/herdr/config.toml` |

## Setup on a new machine

### 1. Packages

```sh
sudo apt install git stow zsh tmux kitty direnv bat curl unzip emacs
chsh -s "$(which zsh)"
```

### 2. Tools the configs expect

Install these before stowing: some installers edit `~/.zshrc`, and that file gets replaced in step 4.

```sh
# oh-my-zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended

# powerlevel10k prompt
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k

# tmux plugin manager
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# fzf
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install --key-bindings --completion --no-update-rc

# atuin (shell history)
curl --proto '=https' --tlsv1.2 -LsSf https://setup.atuin.sh | sh

# uv (used by the `e` emacs function)
curl -LsSf https://astral.sh/uv/install.sh | sh

# JetBrainsMono Nerd Font (kitty, alacritty and the p10k prompt use it)
mkdir -p ~/.local/share/fonts
curl -fLo /tmp/JetBrainsMono.zip https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.zip
unzip -o /tmp/JetBrainsMono.zip -d ~/.local/share/fonts/JetBrainsMono
fc-cache -f
```

Also install [herdr](https://herdr.dev) if you use it.

Also used if present: [yazi](https://yazi-rs.github.io/docs/installation) (`y` function).
The `.zshrc` also adds conda, nvm, pixi, jbang, opencode and CUDA to `PATH`, but only
matters if you install them. A missing tool is skipped, so the shell still starts.

### 3. Clone

Clone into your home folder: stow links into the parent folder of the repo.

```sh
git clone https://github.com/sirtris/dotfiles.git ~/dotfiles
```

### 4. Link the configs

Stow refuses to replace real files, so move the defaults out of the way first:

```sh
mv ~/.zshrc ~/.zshrc.bak
mkdir -p ~/.config   # otherwise stow may link all of ~/.config into one package
cd ~/dotfiles
stow zsh p10k kitty tmux alacritty herdr
```

Leave out any package you don't want. If stow reports another conflict, move that file
away too and run the command again.

### 5. tmux plugins

Start `tmux` and press `Ctrl+Space` then `I` to install the plugins.

### 6. herdr agent integrations

herdr installs its own hooks into each coding agent's config. They are not part of this
repo, so reinstall them for the agents you use:

```sh
herdr integration install claude
herdr integration install opencode
herdr integration install antigravity-cli
```

`herdr integration status` lists every supported agent.

## Day to day

- Edit the files in `~/dotfiles`: the files in `$HOME` are symlinks to them.
- To track a new file, put it in a package folder at the same path it has under `$HOME`,
  for example `nvim/.config/nvim/init.lua`, then run `stow nvim`.
- `stow -D <package>` removes a package's links.

## Notes

- `alacritty.yml` is read by alacritty 0.12 and older, `alacritty.toml` by 0.13 and
  newer (check with `alacritty --version`). Keep both in sync.
- `SSH_AUTH_SOCK` points at the Bitwarden desktop app's SSH agent only while that agent
  is running. Otherwise the system SSH agent and `~/.ssh` keys are used.
- herdr keeps logs, sockets and sessions in `~/.config/herdr` next to its config. The
  package's `.gitignore` keeps everything except `config.toml` out of git. If you change
  settings in herdr's settings screen, check that `ls -l ~/.config/herdr/config.toml`
  still shows a link (`->`). If herdr replaced it with a plain file, move that file to
  `~/dotfiles/herdr/.config/herdr/config.toml` and run `stow herdr` again.

## In-depth tutorial

[Dreams of Autonomy](https://www.youtube.com/watch?v=y6XCebnB9gs)
