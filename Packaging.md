# Linux packages
## Pre-requisites

Install the packages needed to build ``.rpm`` and ``.deb`` packages:

- ``python3-setuptools``
- ``python3-stdeb`` for ``.deb`` packages
- ``rpm`` for ``.rpm`` packages

For example, under Debian-based distribution, run:

.. code:: shell

  sudo apt update
  sudo apt install python3-setuptools python3-stdeb rpm

## ``.rpm`` package

To build the ``.rpm`` package (in ``dist/``), run:

.. code:: shell

  cd ~/git/pybgl/tests/
  python3 setup.py bdist_rpm

## ``.rpm`` package

To build the ``.deb`` package (in ``deb_dist/``), run:

.. code:: shell

  python3 setup.py --command-packages=stdeb.command bdist_deb