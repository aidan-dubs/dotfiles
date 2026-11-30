# Install

```
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply git@github.com:aidan-dubs/dotfiles.git
```

The command for my personal use

```
export SSH_AUTH_SOCK="$HOME/.var/app/com.bitwarden.desktop/data/.bitwarden-ssh-agent.sock"; sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply ssh://git@forge.aidan-w.dev/aidan/dotfiles.git
```
