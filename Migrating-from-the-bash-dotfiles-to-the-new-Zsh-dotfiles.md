These dotfiles were originally bash bashed and [recently changed to Zsh](https://github.com/codfish/dotfiles/pull/8). Run the following when installing the new dotfiles.

```sh
rm -rf ~/.dotfiles
mv ~/.bash_profile.local ~/.zshrc.local
rm /usr/local/bin/aws
git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow
git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask fetch --unshallow

# then install the new ones
sh -c "$(curl -fsSL https://raw.githubusercontent.com/codfish/dotfiles/master/install.sh)"

# OR if you want to fork it and maintain it yourself, fork and then install this way:
DOTFILES_REPO=<yourhandle>/dotfiles sh -c "$(curl -fsSL https://raw.githubusercontent.com/<yourhandle>/dotfiles/master/install.sh)"
```