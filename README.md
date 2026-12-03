# Personal dotfiles

The Bash, Git, Vim, Neovim, and Topgrade files use their home-directory paths.
`.bashrc` loads `.bash_profile` for interactive non-login Bash shells.

## Terminal profiles

- **iTerm2** uses the `Rajat` profile in `OneDark.json`. Import it in iTerm2 and
  set it as the default profile. It starts `/opt/homebrew/bin/bash --login` and
  uses OpenMono Regular at 19 pt, with Iosevka Term Nerd Font for non-ASCII
  characters. Install those fonts separately.
- **Apple Terminal** uses `Clear_Dark.terminal` as both its default profile and
  the profile for new windows on startup. Import it and select **Clear Dark**
  in Terminal's Profiles and General settings.

The standalone One Dark presets are `One_Dark.itermcolors` for iTerm2 and
`One_Dark.terminal` for Apple Terminal.
