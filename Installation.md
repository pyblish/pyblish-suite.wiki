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

# Step 1/3 - Installing the libraries

A vanilla `pip install` is best for learning about and testing Pyblish in a closed, personal environment, as it will install it locally into the system-wide repository of Python packages.

In this case however, we have two variables that differ.

- We'll need to have access to Pyblish from within Maya
- We'd like to have access to Pyblish from a network location.

Thus it is recommended to pull directly from source so as to reap the benefits of bleeding-edge updates.

**Cloning the libraries from a terminal**

1. Launch a terminal
2. Type this in

  ```bash
$ z:
$ cd network_location
$ mkdir pyblish  # Or whichever parent directory you prefer
$ cd pyblish
$ git clone https://github.com/pyqt/python-qt5.git
$ git clone https://github.com/pyblish/pyblish-suite.git
$ cd pyblish-suite
$ git submodule init
$ git submodule update
```

> Note that `python-qt5` is a ~400mb download.

### Qt Configuration

`pip` globally installs a `qt.conf` file next to your Python executable. We'll need to do this manually.

1. In your Python directory

2. E.g. `c:\Python27`

3. Create a file `qt.conf`

4. With this

```bash
[Paths]
Prefix = z:/network_location/pyblish/python-qt5/PyQt5
Binaries = z:/network_location/pyblish/python-qt5/PyQt5
```

4. Make sure to only use *forward slashes* (/) and no back slashes (\\).

4. Where each path must point to the `PyQt5` subdirectory of where you cloned.

<br>
<br>
<br>

# Step 2/3 - Exposing Pyblish to Maya

In order to make Maya aware of Pyblish, we have a number of options.

1. Modify system-wide `PYTHONPATH` prior to launch
2. Modify local `PYTHONPATH` prior to launch (batch files, bootstrappers, etc.)
3. Append to `sys.path` from within the application

(1) might not be feasable for you and (2) requires your users to either manually modify `PYTHONPATH` themselves before running Maya, or that they have access to a script that does it for them.

(3) on the other hand works in any environment as it only ever affects one particular running instance of an application.

**Append the repositories to your `sys.path`**

1. Launch the Maya Script Editor
2. Run this*
  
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

# Step 3/3 - Integrating Pyblish into Maya

The integration is optional but may help your users to get publishing sooner. It takes the form of two file-menu items - "Pyblish" and "Validate".

**To add the file-menu item**

1. Append the following to our `userSetup.py`

 ```python
import pyblish_maya
pyblish_maya.setup()
```
2. Next time you run Maya, you should be seeing a `Publish` and `Validate` menu item in your File-menu.
3. Click the option-box next to the `Publish` menu-item to make sure everything is working. You should be seeing a blank GUI, with a few plug-ins to the right.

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