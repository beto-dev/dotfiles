# dotfiles

Configuraciones personales para zsh (Oh My Zsh), tmux y Alacritty.

## Contenido

| Archivo          | Destino                      |
|-------------------|-------------------------------|
| `zshrc`           | `~/.zshrc`                    |
| `tmux.conf`       | `~/.config/tmux/tmux.conf`    |
| `alacritty.toml`  | `~/.config/alacritty/alacritty.toml` |

## Requisitos previos

- **Oh My Zsh** instalado (necesario para `zshrc`):

  ```sh
  sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
  ```

- **autojump** (usado por el plugin `autojump` en `zshrc`):

  ```sh
  # Arch / Omarchy (no está en los repos oficiales, requiere AUR)
  yay -S autojump
  # o
  paru -S autojump

  # Debian / Ubuntu
  sudo apt install autojump
  ```

- **tmux** y **Alacritty** instalados según tu distribución.

## Importar configuraciones

Clona el repositorio:

```sh
git clone <url-del-repo> ~/Proyectos/dotfiles
cd ~/Proyectos/dotfiles
```

### zsh (Oh My Zsh)

```sh
cp ~/.zshrc ~/.zshrc.bak 2>/dev/null
ln -sf ~/Proyectos/dotfiles/zshrc ~/.zshrc
```

### tmux

```sh
mkdir -p ~/.config/tmux
cp ~/.config/tmux/tmux.conf ~/.config/tmux/tmux.conf.bak 2>/dev/null
ln -sf ~/Proyectos/dotfiles/tmux.conf ~/.config/tmux/tmux.conf
```

### Alacritty

```sh
mkdir -p ~/.config/alacritty
cp ~/.config/alacritty/alacritty.toml ~/.config/alacritty/alacritty.toml.bak 2>/dev/null
ln -sf ~/Proyectos/dotfiles/alacritty.toml ~/.config/alacritty/alacritty.toml
```

> Nota: `alacritty.toml` importa el tema activo de Omarchy (`~/.config/omarchy/current/theme/alacritty.toml`). En un sistema sin Omarchy, elimina o reemplaza esa línea `general.import`.

## Aplicar cambios

```sh
source ~/.zshrc
tmux source-file ~/.config/tmux/tmux.conf   # si tmux ya está corriendo
```

Alacritty recarga su configuración automáticamente al detectar cambios en el archivo.
