## Dotfiles
Configuration files for setup.



### Bashrc 

```bash
cd ~/ && git clone https://github.com/Mattolo4/dotfiles.git
mv ~/.bashrc ~/.bashrc.orig  
ln -s ~/dotfiles/bashrc ~/.bashrc  
```

To confirm the softlink has been created properly:

`ls -l ~/.bashrc`
Expect: 
>  /home/<user>/.bashrc -> /home/<user>/dotfiles/bashrc

