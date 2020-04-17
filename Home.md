This repo is my configuration for Linux environments. In order to use it, follow these steps:

* mkdir .myconfig 
* mkdir repos 
* echo “.myconfig” >>.gitignore 
* git clone --bare https://github.com/joeybernard/myconfig.git $HOME/.myconfig
* alias config="/usr/bin/git --git-dir=$HOME/.myconfig --work-tree=$HOME"
* config checkout
