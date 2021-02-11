# How-to run Idasen-Ui from the source code

**This procedure is for experienced users and not supported for beginners.**

## 1. Install Python 3.8.7 for Windows using Windows installer (64-bit)
    https://www.python.org/downloads/release/python-387/

## 2. Once installed, open a command-prompt window and run each command:

`python -m pip install --upgrade pip`

`python -m pip install --upgrade wheel`

`python -m pip install --upgrade wxpython`

`python -m pip install --upgrade idasen`

## 3. Download idasen-ui source code from the release section
https://github.com/danieldesrochers/idasen-ui/releases/tag/1.1.1

## 4. Extract to the source code to any folder and locate the source file idasen-ui.py
For example  c:\temp\idasen-ui-1.1.1\idasen-ui\idasen-ui.py

## 5. From a command-prompt window, change to the directory of idasen-ui.py, run the python script

`cd c:\temp\idasen-ui-1.1.1\idasen-ui`

`python idasen-ui.py`

## 6. Enable/Disable file logging

By default with version 1.1.1, Myapp.log file will be created next to idasen-ui.py
To disable file logging and log to console, 

- Edit the idasen-ui config file

`   c:\Users\<yourUser>\.config\idasen-ui\idasen-ui.yaml`

- Set log_to_file to 0 

`    log_to_file=0`

