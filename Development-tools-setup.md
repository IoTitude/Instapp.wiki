These were some of the development tools used during the development of Instapp. All of them were not directly related to making the app but were used in other related areas.

## Store Git credentials

You can store git credentials with

```shell
git config --global credential.helper store
```

Note: With `store` option the username and password are stored in **plaintext** on your computer.

Source:  
https://git-scm.com/book/en/v2/Git-Tools-Credential-Storage

## Install Ionic

With Ubuntu 14.04 package manager:

```shell
# Install Node.js 4.x
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install Cordova and Ionic with node package manager
sudo npm install -g cordova ionic
```

Sources:  
https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions  
http://ionicframework.com/getting-started/

## Install BaasBox

```shell
# Requires Java 8
wget --content-disposition http://www.baasbox.com/download/baasbox-stable.zip
unzip baasbox*.zip
rm baasbox*.zip
mv baasbox-*/ baasbox/
cd baasbox/
chmod +x ./start
start
```

## Install pyenv and virtualenv

Pyenv and virtualenv are used to install separated development environments that can have different versions of python installed and also different additional packages.

```shell
# Install pyenv
git clone https://github.com/yyuu/pyenv.git ~/.pyenv

# Add PYENV_ROOT to path
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc

# Enable autocomplete for pyenv
echo 'eval "$(pyenv init -)"' >> ~/.bashrc

# Restart shell
source ~/.bashr

# Install pyenv-virtualenv
git clone https://github.com/yyuu/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv

# Enable automatic activation of virtualenv (optional)
echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bash_profile

# Restart shell
source ~/.bashr
```

Sources:  
https://github.com/yyuu/pyenv  
https://github.com/yyuu/pyenv-virtualenv  

## Install Robot Framework and extendedselenium2library

```shell
# Install with pip
pip install robotframework
pip install robotframework-extendedselenium2library
```

Sources:  
https://github.com/robotframework/robotframework/blob/master/INSTALL.rst#installing-with-pip  
https://github.com/rickypc/robotframework-extendedselenium2library#installation

## Install Oracle Java 8

In Ubuntu 14.04:

```shell
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer

# Check installation
java -version
```
Source:  
http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html
