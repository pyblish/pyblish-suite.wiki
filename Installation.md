> Note that Pyblish is still in early beta and the most up-to-date information about use and installation can be found in [the chat](https://gitter.im/pyblish/pyblish)

To install Pyblish Suite on your system you will need.

1. [Python](https://www.python.org/ftp/python/2.7.9/python-2.7.9.amd64.msi)

<br>
<br>
<br>

[[https://cloud.githubusercontent.com/assets/2152766/6023668/f504a28c-abbd-11e4-82a9-21535f998a37.png|width=130px]]

# Overview

Installing Pyblish is a matter of simply running pip.

```bash
$ pip install pyblish
```

But in an enterprise environment, there are typically more requirements in play that requires us as maintainers to jump through a few hoops so as to make our lives easier. One of those things is installing libraries on many many computers and for it to operate identically on each one.

This guide will show you what these hoops look like and how you can jump through them. It will assume you are running Windows and Maya, in an environment where all workstations have access to a common network drive.

> It's assumed you are *not* launching your applications through any form of wrapper/bootstrap, such as a launcher or handmade `.bat` script. If you are, some of the below can be simplified with a little creativity.

<br>
<br>
<br>

# Download

1. Launch a terminal
2. Type this in

  ```bash
$ z:
$ cd network_location
$ mkdir pyblish  # Or whichever parent directory you prefer
$ cd pyblish
$ git clone https://github.com/pyblish/pyblish-suite.git
$ cd pyblish-suite
$ git submodule init
$ git submodule update
```

> Note that `python-qt5` is a ~400mb download.

### Dependencies

If you don't already have PyQt5.4 installed for Python 2.7 on your system, this is how you get it.

```bash
$ git clone https://github.com/pyqt/python-qt5.git
$ cd python-qt5
$ python -c "import util;util.createqtconf()"
```

<br>
<br>
<br>

# Integration

This next part shows you how to integrate Pyblish with your host.

**Append the repositories to your `sys.path`**

1. Launch the Maya Script Editor
2. Run this
  
```python
import os
import sys

base = r"z:\network_location\pyblish\pyblish-suite"
for repo in ("pyblish", "pyblish-maya", "pyblish-endpoint", "pyblish-qml"):
    # Expose libraries to Maya.
    sys.path.insert(0, os.path.join(base, repo))

    # Also expose libraries to any child processes of Maya (such as our GUI)
    os.environ["PYTHONPATH"] += ";" + os.path.join(base, repo)


# This is required by our GUI, but not Maya
os.environ["PYTHONPATH"] += ";" + os.path.join(base, "python-qt5")
```

  *Where `base` points to where you initially cloned the libraries.

Once done, you should be able to `import` each library within Maya.

```python
import pyblish
import pyblish_maya
import pyblish_endpoint
import pyblish_qml
```

You also have the option of making these additions permanent. This is recommended as it means less work for your users and simplifies management for you.

**To permanently expose Pyblish**

1. Find your `userSetup.py`
2. Add the above `sys.path` modifications into it.

If your studio have a studio-wide `userSetup.py`, this would be the ideal place to store this in order to make Pyblish accessible by everyone sharing it.

<br>
<br>
<br>

# Test

Let's make sure all is well.

**In your Maya Script Editor, type this in**

```python
import pyblish_maya
pyblish_maya.show()
```

You should be seeing the Pyblish graphical interface.

<br>
<br>
<br>

# Maya

As an optional step, you may consider adding Pyblish to your file menu.

1. Append the following to our `userSetup.py`

 ```python
import pyblish_maya
pyblish_maya.setup()
```
2. Next time you run Maya, you should be seeing a `Publish` menu item in your File-menu.

  ![image](https://cloud.githubusercontent.com/assets/2152766/6020724/4122c976-aba7-11e4-9513-58b0f40f9fc5.png)

<br>
<br>
<br>

# Summary

And that's about it. You now have access to Pyblish on any computer across your organisation with access to this one folder.

```bash
z:\network_location\pyblish
```

In this guide, it's assumed that your networked location is "mapped". I.e. has an associated drive-letter, such as `Z:\` or `X:\`.