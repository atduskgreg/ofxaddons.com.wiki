# System Setup

```bash
adduser ofxaddons
usermod -aG sudo ofxaddons
```
Install SSH keys for yourself, and other developers, into `~/home/ofxaddons/.ssh/authorized_keys`
Log out and back in as `ofxaddons`

Edit SSH configuration:
```bash
sudo emacs -nw /etc/ssh/sshd_config
```
Make the following changes:
```
...
PermitRootLogin no
...
X11Forwarding no
...
```

Restart SSH:
```bash
sudo /usr/sbin/invoke-rc.d ssh restart
```

# PosgreSQL
Installed via apt-get:

```bash
apt get install postgresql postgres-contrib
```

# Redis
Installed via apt-get, using wheezy-backports:

```bash
sudo apt-get install -t wheezy-backports redis-server
```

# Ruby
Installed via rbenv:

```bash
apt-get install git-core
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
git clone https://github.com/sstephenson/rbenv-gem-rehash.git ~/.rbenv/plugins/rbenv-gem-rehash
git clone https://github.com/sstephenson/rbenv-vars.git ~/.rbenv/plugins/rbenv-vars
apt-get install build-essential libssl-dev libcurl4-openssl-dev libreadline-dev -y
rbenv install 2.2.2 -k
rbenv global 2.2.2
```

# Rails

createdb ofxaddons


Some of this stuff was cribbed from http://www.pontikis.net/blog/debian-wheezy-web-server-setup