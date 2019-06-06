# Welcome to the Data-Science wiki!

## SOFTWARE
1. "Atom" is my go to text-editor for programming.
2. "Python" is a programming language.

### Enable running Python from the command prompt in Win 10
1. Click the "Start Menu".
2. Type "Advanced System Settings" and press enter.
3. Click "Environment Variables.
4. Select "path" in the "System Variables" window.
5. Click new and add the directory containing your Python executable.
6. Open a new command prompt and type "python --version", if it says the version, then you did it right!

### Install pip in Win 10
1. Download the get-pip.py file.
2. In the command prompt, navigate to the directory where get-pip.py is.
3. Type "python get-pip.py"
4. Follow the same directions as above for adding the directory containing pip (it's the same path to the python directory/Scripts).
5. Open a new command prompt and type/run "pip --version", if it says the version, then you did it right!

### Install Python Language Server in Win 10
1. Open the command prompt and type/run "python -m pip install python-language-server[all]"

## ATOM Packages

### Install the "ide-python" package to enable Python Language Support for Atom-IDE.
1. If not already open, navigate to Packages:Settings View:Install Packages/Themes in the menu bar.
2. Search and install "ide-python".
3. Under Settings, set the path to the path for your python directory.
4. Enable the package, if you do not receive any errors, then you did it right!

### Install the "Scripts" package to run scripts from many different programming languages in Atom.
_NOTE: THIS PACKAGE DOES NOT HAVE THE CAPABILITY TO RUN programs which receive user input (STDIN), however it will tell you how long your package takes to run without any additional scripting._
1. If not already open, navigate to Packages:Settings View:Install Packages/Themes in the menu bar.
2. Search and install "Scripts".

### Install the "Hydrogen" package for interactive coding in Python, R, Javascript, and other Jupyter kernels.
1. If not already open, navigate to Packages:Settings View:Install Packages/Themes in the menu bar.
2. Search and install "Scripts".
3. Open the command prompt and type/run "python -m pip install ipykernel".
4. Then, type/run "python -m ipykernel install --user".
5. If you receive a module error when you try to run a script, go to the command prompt and follow the next 2 steps.
6. Type/run "apm uninstall hydrogen".
7. Type/run "apm install hydrogen".