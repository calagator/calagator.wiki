Ruby Upgrade Guide for Debian and Ubuntu

# Ruby Upgrade Guide for Debian and Ubuntu

There's a vulnerability in Ruby, here's the steps needed to compile new packages for the production server:

~~~~ {.prettyprint}
# Switch to root
sudo -s

# Install pre-requisites
apt-get install -y devscripts build-essential fakeroot

# Make a working directory and change into it
mkdir -p /root/rubyfix
cd !$

# Download sources from either:
# http://packages.ubuntu.com/gutsy-updates/ruby1.8
# http://packages.ubuntu.com/hardy/ruby1.8
# E.g.
wget http://archive.ubuntu.com/ubuntu/pool/main/r/ruby1.8/ruby1.8_1.8.6.111-2ubuntu1.dsc \
http://archive.ubuntu.com/ubuntu/pool/main/r/ruby1.8/ruby1.8_1.8.6.111.orig.tar.gz \
http://archive.ubuntu.com/ubuntu/pool/main/r/ruby1.8/ruby1.8_1.8.6.111-2ubuntu1.diff.gz

# Unpack and enter directory
tar xvfz *.tar.gz
cd `find . -maxdepth 1 -type d -name 'ruby*'`

# Apply maintainer's patches
gunzip -c ../*.diff.gz | patch -p1

# Add new entry to debian/changelog
vim debian/changelog

# Build packages
debuild -us -uc

# Above step will likely fail as patches don't apply. Move broken patches to debian/patches-broken

# Rerun code to "Build packages"

# When succeeds, install new packages except for the emacs stuff
find .. -maxdepth 1 -type f -name '*.deb' -print0 | grep -v elisp | xargs -0 dpkg -i
~~~~



INITIAL REVIEW NEEDED
