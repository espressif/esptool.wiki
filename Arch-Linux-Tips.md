Arch Linux ships its default `python` executable as Python 3, not Python 2 like almost everywhere else (and as [recommended by PEP-394](https://www.python.org/dev/peps/pep-0394/)). 

As discussed in [various issues](https://github.com/themadinventor/esptool/issues/21), we can't change to `/usr/bin/env python2` without breaking other platforms.

Recommended fixes for Arch users are:

# Use pip2

```
sudo pacman -S python2-pip
sudo pip2 install esptool
```

... you get the latest stable version as `/usr/bin/esptool.py`, and it correctly uses Python 2 when you run it.

# Install Development Version

If you'd like the latest development version from github, instead:

```
sudo pacman -S python2-pip
git clone git@github.com:themadinventor/esptool.git
cd esptool
sudo pip2 install .
```

# Use 'Development Mode'

If you want to run the current development version while making changes to it, you can use pip's "[development mode](http://python-packaging-user-guide.readthedocs.org/en/latest/distributing/#working-in-development-mode)" to install esptool.py but have it link to your local directory:

```
sudo pacman -S python2-pip
cd /directory/with/esptool
sudo pip2 install -e .
```

... you will get a file `/usr/bin/esptool.py` that correctly uses Python 2 to launch the local directory's copy of esptool.py.

# Other Fixes

The other discussed fix is supporting both Python 2 and 3 concurrently. [More discussion here](https://github.com/themadinventor/esptool/issues/21).