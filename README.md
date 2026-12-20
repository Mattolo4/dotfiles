## Dotfiles
Configuration files for setup.



### Bashrc 

```bash
cd ~/ && git clone https://github.com/Mattolo4/dotfiles.git --recurse-submodules
mv ~/.bashrc ~/.bashrc.orig  
ln -sfn "$HOME/dotfiles/bashrc" "$HOME/.bashrc"
```

To confirm the softlink has been created properly:

`ls -l ~/.bashrc`
Expect: 
>  /home/<user>/.bashrc -> /home/<user>/dotfiles/bashrc

### Theme
```bash
ln -sfn "$HOME/dotfiles/oh-my-bash" "$HOME/.oh-my-bash"
```

### global_gitignore

```bash
git config --global core.excludesfile ~/dotfiles/.gitignore_global
```
