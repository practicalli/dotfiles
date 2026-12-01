# Configuration files for common tools

Configuration files for command line, desktop and software development tools:

* Debian Linux - post install, TUI & dev tool scripts
* Git client - multiple identities select on path, command aliases, clone short-cuts, SSH signing & allowed signatures
* [kitty terminal](https://sw.kovidgoyal.net/kitty/) configuration - font, symbol mappings for nerdfonts, light and dark terminal colorschemes
* `shell-aliases` common aliases used by all shells (bash, zsh)
* [Starship](https://starship.rs/) cross-shell prompt config with a customised [Catppuccin Powerline theme](https://starship.rs/presets/catppuccin-powerline)
* Zsh - Practicalli configuration based on [Prezto community config](https://github.com/sorin-ionescu/prezto)
* aws - config with profiles and single sign-on with okta
* regolith-desktop - i3 tiling manager on Ubuntu linux distribution (tweaks)
* clojure - [cljstyle](https://github.com/greglook/cljstyle) formatting rules


```none
██████╗ ██████╗  █████╗  ██████╗████████╗██╗ ██████╗ █████╗ ██╗     ██╗     ██╗
██╔══██╗██╔══██╗██╔══██╗██╔════╝╚══██╔══╝██║██╔════╝██╔══██╗██║     ██║     ██║
██████╔╝██████╔╝███████║██║        ██║   ██║██║     ███████║██║     ██║     ██║
██╔═══╝ ██╔══██╗██╔══██║██║        ██║   ██║██║     ██╔══██║██║     ██║     ██║
██║     ██║  ██║██║  ██║╚██████╗   ██║   ██║╚██████╗██║  ██║███████╗███████╗██║
╚═╝     ╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝   ╚═╝   ╚═╝ ╚═════╝╚═╝  ╚═╝╚══════╝╚══════╝╚═╝
```

## Sponsor Practicalli

[![Sponsor Practicalli via GitHub](https://raw.githubusercontent.com/practicalli/graphic-design/live/buttons/practicalli-github-sponsors-button.png)](https://github.com/sponsors/practicalli-johnny/)

All sponsorship funds are used to support the continued development of [Practicalli series of books and videos](https://practical.li/), although most work is done at personal cost and time.

Thanks to [Cognitect](https://www.cognitect.com/), [Nubank](https://nubank.com.br/) and a wide range of other [sponsors](https://github.com/sponsors/practicalli-johnny#sponsors) for your continued support

## Contributing

Contributions are most welcome for Practicalli Books and project.  However, as this is a personal journal, this specific repository does not take pull requests.

Please read the [detailed Practicalli contributing page](https://practical.li/contributing/) to help you to help Practicalli.


## Install

Clone this project.

Create symbolic links in the `~/.config/` directory for each file or directory you wish to use.  Or copy useful parts into your own configuration files.

 The [install-configs.sh](https://github.com/practicalli/dotfiles/blob/main/debian-linux/practicalli/install-configs.sh) bash script in the [Practicalli dotfiles repository](https://github.com/practicalli/dotfiles/tree/main/debian-linux) to download the Practicalli dotfiles repository and link Practicalli configs in `~/.config/`.

Practicalli follows the FreeDesktop.org XDG basedir specification for configuration files, with `$XDG_CONFIG_HOME` set to `$HOME/.config`.

> NOTE: Using `$HOME/.config` simplifies versioning of configuration files compared to using the root of a user account, i.e. `$HOME`.

> Learn more about [configuring the FreeDesktop.org XDG basedir standard for development tools](https://practical.li/blog/freedesktoporg-xdg-standard-for-clojure-development-tools/)


## Other tool configurations

Tools with a larger configuration have been separated into their own repositories for convenience.

* [practicalli/clojure-lsp-config](https://github.com/practicalli/clojure-lsp-config) - Clojure LSP and cljfmt configuration
* [practicalli/spacemacs.d](https://github.com/practicalli/spacemacs.d/) - Clojure & LSP focused configuration for Spacemacs
* [practicalli/astronvim-config](https://github.com/practicalli/astronvim-config) Clojure development with Neovim with AstroNvim
