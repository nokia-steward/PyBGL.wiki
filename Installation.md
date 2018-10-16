# Install dependencies
## Debian, Ubuntu, etc.

```
sudo apt-get update
sudo apt-get install git python3 python3-setuptools
```
## Windows

* Install [anaconda python3](https://www.anaconda.com/download/#linux)
* Install [cygwin](https://www.cygwin.com/) (and git inside), or directly a [git client](https://git-scm.com/downloads) for windows.

# Installing of PyBGL

From you shell (cygwin / Git bash if you are under Windows)
```
mkdir ~/git
cd ~/git
git clone https://github.com/nokia/PyBGL
cd ~/git/PyBGL
sudo python3 ./setup.py install
```

# Test

Check if you can import pybgl from your Python3 interpreter.
```
python3
>>> import pybgl
```
