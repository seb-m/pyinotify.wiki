## Dependencies

* Linux Kernel >= 2.6.13
* Python (CPython) >= 2.4
* Libc >= 2.4
* ctypes module is [[part of standard library|http://docs.python.org/lib/module-ctypes.html]] since Python 2.5 and can be installed on Python 2.4 through [[this module|http://python.net/crew/theller/ctypes/]]
* [optional] [[Epydoc|http://epydoc.sourceforge.net/]] (only needed for extracting docstrings and regenerate documentation)


## Install Pyinotify on Python 2.4+

1. Make sure easy_install is installed:
```sh
   sudo apt-get install python-setuptools
   # or alternatively
   wget http://peak.telecommunity.com/dist/ez_setup.py
   sudo python ez_setup.py
```
2. Install pyinotify:
```sh
   sudo easy_install pyinotify
```
3. Check pyinotify is working alright [run pyinotify from command line and watch /tmp (default watched directory)]
```sh
   python -m pyinotify -v
```

## Install Pyinotify on Python 3.x

Python 3 brings lot of changes it currently seems impossible to maintain a single code for all Python versions >= 2.4. If you intend to use Pyinotify with Python versions >= 3.0 then you should proceed like this:

1. Download [[Pyinotify 0.8.9+|http://seb.dbzteam.org/pub/pyinotify/releases]] or a [[snapshot|http://github.com/seb-m/pyinotify/archives/master]]
2. Uncompress it, cd to its root directory then for instance assuming your target Python interpreter is Python3.1 type:
```sh
   sudo python3.1 setup.py install 
```

## Generate Documentation

You can [[browse the documentation online|http://seb-m.github.com/pyinotify/]] or you can generate it directly from the source code with [[Epydoc|http://epydoc.sourceforge.net/]]:

1. Install a recent version of Epydoc (package python-epydoc on Debian/Ubuntu systems)
2. Run this command:
```sh
   make doc
```
3. It should have generated a bunch of html files under docstrings/
