# Install dependencies
## Debian, Ubuntu, etc.

```
sudo apt-get update
sudo apt-get install git python3
```

# Installation of PyBGL

```
mkdir ~/git
cd ~/git
git clone https://github.com/nokia/PyBGL
cd PyBGL
sudo python3 ./setup.py install
```

# Test

Check if you can import pybgl from your Python3 interpreter.
```
python3
>>> import pybgl
```
