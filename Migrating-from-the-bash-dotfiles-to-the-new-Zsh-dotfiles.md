These dotfiles were originally bash bashed and [recently changed to Zsh](https://github.com/codfish/dotfiles/pull/8). Run the following when installing the new dotfiles.

```sh
rm -rf ~/.dotfiles
mv ~/.bash_profile.local ~/.zshrc.local
rm /usr/local/bin/aws
git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow
git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask fetch --unshallow
sh -c "$(curl -fsSL https://raw.githubusercontent.com/codfish/dotfiles/master/install.sh)"
brew link --overwrite awscli
```