
This is mostly a note to myself on how to set up a fresh Linux system for Development. 
You can use the instructions to install the same setup in your system.

#### Important Disclaimer

Open source software changes rapidly and usually with no concern for backwards compatibility.
I learned this **the hard way** when installing my dotfiles in a new Mac (see set up for Mac in this Wiki). Newest tmux and neovim versions 
introduced changes that broke my configurations resulting in annoying bugs. Fixing these bugs sometimes takes
a persistent and time consuming research on relevant online resources.
Just keep this in mind while installing my dotfile configuration in your system. I did the best I could to document my
installation during an actual new setup.

  ###  Bare Essentials
  ---
  Download  and install [Chrome](https://www.google.com/chrome)

 ### Install terminator terminal
 ---
 `sudo apt-get install terminator`

 ### Git  
 ---
`ssh-keygen -t rsa -C "user@whatever.com"`
 Copy the contents of the public key `/home/{user}/.ssh` in my github and bitbucket key configurations.


 ### ZSH  
 --- 
Keep it simple, skip the script (`dotfiles\scripts`) in dotfiles and just:  
`sudo apt-get install zsh`

 #### Make zsh default shell 
  Add in .bashrc to make zsh default shell  
``` 
if [ -t 1 ]; then
 exec zsh
fi
```

 #### Install Powerline Fonts for Neovim
 Download and install [Powerline fonts.](https://github.com/powerline/fonts)  
`cd fonts && install.sh`
 
 #### Devicons for NeoVim 
 Make sure `neovim/plugins.vim` file in `dotfiles` contains `Plug 'ryanoasis/vim-devicons'`    
See installation options in [nerd-fonts](https://github.com/ryanoasis/nerd-fonts#font-installation). 

After you have installed powerline fonts and nerd fonts you have to use them in your terminal (terminator or your favorite one).
Go to terminator preferences and assign your favorite powerline font as the main editor font, and your favorite
nerd font as the non-character font (used to render file-icons among other eye candy).

##### Note: For Windows Linux Subsystem also install fonts in Windows 10 

#### Install **oh-my-zsh**:
`curl -L https://github.com/robbyrussell/oh-my-zsh/raw/master/tools/install.sh | sh`

#### Install bullet train theme, as seen in my repo screenshot.
 Optional of course, you can use any other zsh theme.
`git clone git@github.com:caiogondim/bullet-train.zsh.git`
`mv bullet-train.zhs/bullet-train.zsh-theme ~/.oh-my-zsh/themes` (may already be there though.)
 The defaul `.oh-my-zsh.zsh` will be later overwritten from my dotfiles.

###  Ruby
---
Mainly for awesome [tmuxinator gem](https://github.com/tmuxinator/tmuxinator)

#### Install `ruby-install`
````
wget -O ruby-install-0.6.1.tar.gz https://github.com/postmodern/ruby-install/archive/v0.6.1.tar.gz
tar -xzvf ruby-install-0.6.1.tar.gz
cd ruby-install-0.6.1/
sudo make install
````

#### Install latest ruby or any other version
`ruby-install ruby 2.5.1`

#### Install chruby (ruby version manager). Optional.
````
wget -O chruby-0.3.9.tar.gz https://github.com/postmodern/chruby/archive/v0.3.9.tar.gz
tar -xzvf chruby-0.3.9.tar.gz
cd chruby-0.3.9/
sudo make install
````
Set up chruby  
`sudo ./scripts/setup.sh`

##### Useful gems
 `sudo gem install rubocop rubocop-rspec starscope ruby-beautify haml-lint scss-lint mdl neovim && npm install js-beautify && install exuberant-ctags && install xclip rcodetools`  
 
##### Tmuxinator 
 `sudo gem install tmuxinator`

### Python    
---
Proper python environment is needed for neovim.  
neovim is the required pip module, jedi for python completion,  mistune for markdown completion (optional).

````
sudo apt-get update && sudo apt-get -y upgrade
sudo apt-get install python-pip
sudo apt-get remove python3-pip
sudo apt-get install python3-pip
pip install --upgrade pip

pip2 install  \
virtualenv \
flake8 \
isort \
jedi \
mistune \
psutil \
psutil \
setproctitle \
neovim \

pip3 install \
virtualenv \
flake8 \
isort \
jedi \
mistune \
psutil \
psutil \
setproctitle \
neovim \

````


#### Install pyenv for python version management 

`git clone https://github.com/pyenv/pyenv.git ~/.pyenv`  
Make sure `.zshenv` includes paths for `PYENV_ROOT` and `PATH` addition. My dotfiles `.zshenv` includes these, you
may need to adjust.

##### virtualenv
`git clone https://github.com/pyenv/pyenv-virtualenv.git $(pyenv root)/plugins/pyenv-virtualenv`

#### Install latest python 2 and 3 versions
````
pyenv install 2.7.14
pyenv install 3.6.5

pyenv virtualenv 2.7.14 neovim2 # This fails!
pyenv virtualenv 3.6.5 neovim3

pyenv activate neovim2
pip install neovim
pyenv which python  # Note the path

pyenv activate neovim3
pip install neovim
pyenv which python  # Note the path
`````

 The following is optional, and the neovim3 env is still active
 This allows flake8 to be available to linter plugins regardless
 of what env is currently active.  Repeat this pattern for other
 packages that provide cli programs that are used in Neovim.  
 ````
pip install flake8
ln -s `pyenv which flake8` ~/bin/flake8  # Assumes that $HOME/bin is in $PATH
````
Now that you've noted the interpreter paths, add the following to your `init.vim` file:  
(These lines are already there, just adjust the path)

`let g:python_host_prog = '/full/path/to/neovim2/bin/python'`  
`let g:python3_host_prog = '/full/path/to/neovim3/bin/python'`  


### Install tmux
---
 One of two ways:  
 1) `sudo apt-get install tmux`
 
 2) Run script, (edit version first)
 `./dotfiles/scripts/tmux_install.sh`


###### You may not able to render powerline fonts in tmux 
 (bottom bar in screenshot).See my disclaimer on top of this page.
 I was not able to make this work with the newer version of tmux.

### Install Neovim
---
````
sudo apt-get install software-properties-common python-dev python-pip python3-dev python3-pip
sudo add-apt-repository ppa:neovim-ppa/unstable
sudo apt-get update
sudo apt-get install neovim
````

### Install dotfiles
---
 `git clone git@github.com:kabasakalis/dotfiles.git` in your home folder.  
 `cd dotfiles`    
 `git submodule update --init --recursive`  (fetches dotbot)  
  `./dotbot/bin/dotbot -d ~/dotfiles -c ~/dotfiles/install.conf.yaml`  

#### Start Neovim inside your terminal (ex. terminator)
 Start your terminal and then neovim with `nvim` executable and type command  
 `:PlugInstall` (Plugins may install automatically on neovim startup).
 
 #### Tmuxinator sessions 
Create yml configuration files inside `dotfiles/tmuxinator` folder, with name `name`,
and start the session with alias `txs name`. Stop session with `tks name`.
 
 #### Check Health of Neovim Installation
 In neovim run  `:checkheath` and make sure there are no errors or warnings.
 
