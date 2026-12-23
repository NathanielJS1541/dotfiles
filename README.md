# dotfiles

[NathanielJS1541's](https://github.com/NathanielJS1541/) dotfiles, managed with
[`chezmoi`](https://chezmoi.io).

## Setup

The dotfiles in this repo can be set up on your machine using `chezmoi init` as
described below. Some of the configurations may require additional programs to
be installed on your machine; see [requirements](#requirements) for a complete
list.

> [!WARNING]
> This repo includes a [`chezmoi` config template](.chezmoi.toml.tmpl). This
> will cause `chezmoi init` to create or update the
> [config file](https://www.chezmoi.io/reference/configuration-file/) on your
> machine. This **will** overwrite any existing `chezmoi` config file!

1. [Install `chezmoi`](https://www.chezmoi.io/install/).
2. Initialise `chezmoi` with this repository using either SSH or HTTPS:
   - Using SSH: `chezmoi init git@github.com:NathanielJS1541/dotfiles.git`
   - Using HTTPS: `chezmoi init https://github.com/NathanielJS1541/dotfiles.git`
3. Review the config changes before applying them with `chezmoi diff`. Check the
   diff carefully, especially for files that already exist and may be changed or
   overwritten.
4. Finally, apply the dotfiles with `chezmoi apply`.

## Requirements

The links to each program that this repo stores configurations for, along with
links to other programs those configurations depend on, are listed in the
following sections for convenience.

### Tealdeer

The [tealdeer config](.chezmoitemplates/tealdeer_config.toml) has no
requirements beyond
[installing tealdeer](https://docs.tealdeer.org/stable/installing.html) itself.

> [!IMPORTANT]
> Install tealdeer using [`scoop`](https://scoop.sh/) on Windows to use the
> configuration "as-is", since the configuration file will be written to
> `~\scoop\persist\tealdeer\config.toml`.

The tealdeer config is stored as a
[template](https://www.chezmoi.io/reference/special-directories/chezmoitemplates/)
to allow the same configuration to be placed at different paths on different
platforms. This is achieved using some [`.chezmoiignore`](.chezmoiignore) rules;
see
[here](https://www.chezmoi.io/user-guide/manage-machine-to-machine-differences/#handle-different-file-locations-on-different-systems-with-the-same-contents)
for more information.
