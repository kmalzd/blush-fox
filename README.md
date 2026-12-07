# Blush Fox

Blush Fox is a custom Oh My Zsh prompt with a rose-pink frame, blush text, and emoji accents. It shows your current directory and displays the branch and working tree status inside Git repositories.

## Preview

![Blush Fox prompt preview with rose-pink lines, a flower, a Git branch, and a sparkle](preview.png)

## Install

With Oh My Zsh already installed, download `blush-fox.zsh-theme` and run these commands from the folder where you saved it:

```sh
mkdir -p "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes"
cp blush-fox.zsh-theme "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/"
```

Set `ZSH_THEME="blush-fox"` in `~/.zshrc` above the line that loads Oh My Zsh, then run `source ~/.zshrc`.

## Credits

Blush Fox adapts the [Fox prompt from Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh/blob/master/themes/fox.zsh-theme) and uses this [pink palette from Coolors](https://coolors.co/palette/f5e3e0-e8b4bc-d282a6-6e4555-3a3238). The upstream MIT notice is included in [LICENSE](LICENSE) and in the theme file.
