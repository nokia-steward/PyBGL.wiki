# Overview

[Graphviz](https://en.wikipedia.org/wiki/Graphviz) is a well-known tool dedicated to export graph in various formats (e.g. svg, jpg, etc.). If you are working in a Jupyter ipython notebook, it is possible to display [Graphviz](https://en.wikipedia.org/wiki/Graphviz) results directly in your Jupyter notebook using the `gvmagic` extension.

Note that graphviz provides several engine to compute how to place the vertices of your graph in the output image. For small graphs, you should use  ̀dot`. For large graphs, prefer `fdp` which is significantly faster.

# Graphviz
## Installation

* **Windows:** Install [Cygwin](www.cygwin.com).
* **Debian / Ubuntu**
```sh
sudo apt-get update
sudo apt-get install graphviz
```

## Usage

See `man dot`.

# Jupyter notebook
## Installation

* **Windows:** Install [anaconda](https://www.anaconda.com/distribution/)
```sh
  conda install -c conda-forge jupyter_contrib_nbextensions
```

* **Debian / Ubuntu**

```sh
 sudo apt-get update
 sudo apt-get install jupyter-notebook
```
* Under Linux, [anaconda](https://www.anaconda.com/distribution/)-based installation can also be considered.

## Usage

* **Anaconda installation**

```sh
jupyter notebook
```

* **Debian / Ubuntu**

```sh
jupyter-notebook
```

# gvmagic
## Installation

* **Anaconda**
```
sudo jupyter nbextension install https://raw.github.com/cjdrake/ipython-magic/master/gvmagic.py
jupyter nbextension list
mkdir -p ~/.ipython/extensions/
ln -s /usr/local/share/jupyter/nbextensions/gvmagic.py ~/.ipython/extensions/gvmagic.py
```

* **Debian / Ubuntu**
```sh
sudo jupyter-nbextension install https://raw.github.com/cjdrake/ipython-magic/master/gvmagic.py
jupyter-nbextension list
mkdir -p ~/.ipython/extensions
ln -s /usr/local/share/jupyter/nbextensions/gvmagic.py ~/.ipython/extensions/gvmagic.py
```
## Usage

In your notebook, execute a code cell containing:

```python
%reload_ext gvmagic
%dotstr 'digraph G {0 -> 1}'
```