# Neovim

## pynvim
Deoplete uses this. 
```
Supports python 2.7, and 3.4 or later.

pip2 install pynvim
pip3 install pynvim
```

## vim-plug
The large majority of my neovim plugins are managed using vim-plug, a package manager within neovim.

To install vim-plug:
```
curl -fLo ~/.local/share/nvim/site/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```
Then call `:PlugInstall` within neovim to install all plugins.