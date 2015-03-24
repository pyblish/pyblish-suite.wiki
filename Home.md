Welcome to the pyblish-suite wiki!

# Installation

```bash
$ git clone
$ cd pyblish-suite
$ git submodule init
$ git submodule update
```

As each repository contains a Python package, you'll then need to append each repository to your `PYTHONPATH`.

Here is one way of appending each path on Windows.

**pyblish-suite-env.bat**

```cmd
@echo off
set base=c:\your\path\to\pyblish-suite
set PYTHONPATH=%base%\pyblish;%PYTHONPATH%
set PYTHONPATH=%base%\pyblish-maya;%PYTHONPATH%
set PYTHONPATH=%base%\pyblish-endpoint;%PYTHONPATH%
set PYTHONPATH=%base%\pyblish-qml;%PYTHONPATH%
```

You can then initialise the environment by calling this script.

```cmd
$ pyblish-suite-env.bat
$ python
>>> import pyblish
```