# Installation Guide

## On a new MacOS
* Register the laptop in the MDM if needed
* Update MacOS
* SSH configuration
  - Copy SSH keys to (`~/.ssh`) from previous computer or from 1password
  - `chmod -R 700 ~/.ssh`
* GPG configuration
  - Migrate GPG keys (`~/.gnupg`) from previous computer or from 1password
  - `chmod -R 700 ~/.gnupg`
* Install basic software:
  - Firefox
  - iterm
  - hiddenbar
  - 1password
  - Bitwarden
* Configure keyboard input sources
  - Configure `Preferences/Keyboard/Shortcuts` for English & Spanish layouts.
  - Configure `Preferences/Keyboard/Shortcuts` Ctrl+Alt+Space for next keybard layout.
* Create worspace folders (`personal`, `tw`, `work`) and create:
  - environment.folder
  - gitconfig.folder
    ```
    [core]
      sshCommand = ssh -i ~/.ssh/<SSH_KEY> -F /dev/null
    [user]
      name = <USERNAME>
      email = <EMAIL>
      signingkey = <GPG_SIGNING_KEY>
    ```
* Clone dotfiles in ` <PERSONAL_PATH>/dotfiles`
* Setup MacOs by executing `<DOTFILES>/os/mac/mac-os_setup.sh`
  - Mouse natural gestures
* Install core software `$ brew bundle --file=<DOTFILES>/os/mac/brew/Brefile`
* Configure iterm
  - Set profiles (personal, client, etc)
  - Set bash as default shell
  - Set default folder per profile
  - Select load preferences from URL and use `<PERSONAL_PATH>/dotfiles/os/mac/iTerm`.
  - Create symbolic links to
    - `.emacs`
    - `.inputrc`
    - `.gitconfig`
    - `.bash_profile`
* Configure shell
  - Configure starsship configuration in `<PERSONAL_PATH>/dotfiles/os/mac/starship.toml`
  - Install Nerd Fonts for starship (0xProto Nerd Font) and iterm. Set font to "0xProto Nerd Font Mono" in iterm profiles (Text tab).
  - Create `ws` folders
  - Create `<ws>.env` files.
  - Set `direnv` configuration in `.envrc` for each workspace folder from the template in `<PERSONAL_PATH>/dotfiles/config/direnv/.envrc.template`
* Configure act to work with colima: ~/.actrc from the template in `<PERSONAL_PATH>/dotfiles/config/act/.actrc`
* Configure colima with the template in `<PERSONAL_PATH>/dotfiles/config/colima/colima.yaml`
* Zed configuration
  - Load zed configuration in `<PERSONAL_PATH>/dotfiles/editors/zed`
  - Install icon theme "Material Icon Theme"
  - Install themes "Catppuccin". Set Catppuccin Frappé no italics"
  - Install extensions (depending on the language).
* Configure Firefox with extensions:
  - 1password
  - CleanURLs
  - Cookie AutoDelete
  - Decentralizedeyes
  - Disconnect
  - DuckDuckGo Privacy Essentials
  - Easy Container Shortcuts
  - Fireefox Multi-Account Containers
  - Gitako
  - Mailvelope
  - Privacy Badger
  - uBlock Origin
* Install additional software:
  - Google Drive
  - Yubikey manager
  - DisplayLink manager
* If using colima, install docker plugins:
  - Make sure docker-buildx and docker-compose brew formulae are installed.
  - `ln -sfn $(brew --prefix)/opt/docker-buildx/bin/docker-buildx ~/.docker/cli-plugins/docker-buildx`
  - `ln -sfn $(brew --prefix)/opt/docker-compose/bin/docker-compose ~/.docker/cli-plugins/docker-compose`
* Firefox tunning
  - Extensions:
    - 1password
    - CleanURLs
    - Cookie AutoDelete
    - Decentralizedeyes
    - Disconnect
    - Easy Container Shortcuts
    - Fireefox Multi-Account Containers
    - Privacy Badger
    - uBlock Origin
  - Startup page
  - Search engine
  - Bookmarks
  - DNS over HTTPS
  - Passwords and auto-fill
  - Downloads
  - AI controls
- OS tunning
  - Gestures
  - Emoji picker shortcut
  - Toolbar customization
    - Remove loupe
    - Visible in all screens
  - Stage manager & widgets
  - Spoolight search
  - Finder settings (view settings)
