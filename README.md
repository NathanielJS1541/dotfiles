# dotfiles

[NathanielJS1541's](https://github.com/NathanielJS1541/) dotfiles, managed with
[`chezmoi`](https://chezmoi.io).

This repo is primarily for me to manage my own dotfiles across multiple
machines, but I have tried to make sure they are driven by configuration file
[data](https://www.chezmoi.io/reference/configuration-file/variables/#data) so
they can theoretically be used by anyone. You will likely find these
configurations quite opinionated if you do decide to use them, though...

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

1. [Install `git`](https://git-scm.com/install/)
   - To use these dotfiles "as-is", install Git for Windows using
     [`scoop`](https://scoop.sh/). The [git config](#git) contains Windows and
     WSL variants that assume Scoop's installation layout.
2. [Install `chezmoi`](https://www.chezmoi.io/install/).
3. Initialise `chezmoi` with this repository using either SSH or HTTPS:
   - Using SSH: `chezmoi init git@github.com:NathanielJS1541/dotfiles.git`
   - Using HTTPS: `chezmoi init https://github.com/NathanielJS1541/dotfiles.git`
4. If prompted, enter the relevant configuration values if they are not already
   defined on your system.
5. Review the config changes before applying them with `chezmoi diff`. Check the
   diff carefully, especially for files that already exist and may be changed or
   overwritten.
6. Finally, apply the dotfiles with `chezmoi apply`.

## Requirements

The links to each program that this repo stores configurations for, along with
links to other programs those configurations depend on, are listed in the
following sections for convenience.

### Git

The [git config](dot_config/git/config.tmpl) relies on quite a few programs
being present on the system beyond [`git` itself](https://git-scm.com/install/),
all of which are documented below with links to the installation instructions:

- [`git-credential-manager`](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/install.md)
  - This is included in the "portable" distributions of `git` for Windows that
    are installed when using [`scoop`](https://scoop.sh/).
  - In WSL, the configuration resolves the Windows user profile and invokes
    the Git Credential Manager installed using [`scoop`](https://scoop.sh/)
    (`/mnt/c/Users/<UserName>/scoop/apps/git/current/ucrt64/bin/git-credential-manager.exe`).
    This lets WSL access credentials stored on the Windows host.
- [`git-lfs`](https://github.com/git-lfs/git-lfs#installing)
- [`git-quick-stats`](https://github.com/git-quick-stats/git-quick-stats#installation)
  - This configuration assumes `git-quick-stats` is installed using
    [`scoop`](https://scoop.sh/) on Windows, and its alias is hard-coded to
    `~\scoop\apps\git-quick-stats\current\git-quick-stats`
- [`gpg`](https://gnupg.org/download/index.html)
  - The Windows configuration uses `C:\Program Files\GnuPG\bin\gpg.exe` so
    signing uses GnuPG and the keys from the Windows GPG keyring.
  - The WSL configuration invokes `/mnt/c/Program Files/GnuPG/bin/gpg.exe` to
    use the host Windows GPG keyring.
- [`nvim` and `nvimdiff`](https://neovim.io/doc/install/)
- `ssh`
  - On Windows (or in WSL)
    [enable the OpenSSH client](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui&pivots=windows-11)
    to use this configuration "as-is".
  - The Windows configuration uses the system OpenSSH client
    (`C:/Windows/System32/OpenSSH/ssh.exe`), rather than Git for Windows'
    bundled SSH client, so Git can access keys loaded into the Windows OpenSSH
    agent.
  - The WSL configuration invokes `/mnt/c/Windows/System32/OpenSSH/ssh.exe` to
    access the keys added to the host Windows OpenSSH agent.

> [!IMPORTANT]
> This configuration sets `core.untrackedCache = true`, which may not be
> compatible with all systems. Test `mtime` on your system with
> `git update-index --test-untracked-cache`. If this test fails, the
> [template](dot_config/git/config.tmpl) will need to be updated to set
> `untrackedCache = false` on that machine.

Finally, to ensure the [Dracula `git` theme](dot_config/git/dracula_dark_theme)
used in the [config](dot_config/git/config.tmpl) looks correct,
[configure your terminal](https://draculatheme.com/git#activating-theme) to also
use the Dracula theme.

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
