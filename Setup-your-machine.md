This page explains how to install Python and the Jupyter editor in your machine.

## Install Python
1. Visit the [download page of Python](https://www.python.org/downloads/)
2. Download the most recent version of Python for your machine
3. Install the downloaded package
    1. If requested, select 'Add Python to PATH'
    2. If requested, disable path length limit
4. Test your Python installation
   1. Open a terminal (Unix, Mac OS) or command prompt (Windows - just search for cmd)
   2. Type `python3 --version`. You should get: `Python 3.8.2`
   3. Otherwise type `python --version`. You should get: `Python 3.8.2`
   4. Restart your machine

## Install Jupyter
1. Open a terminal/command prompt 
2. Install jupyter typing `python3 -m pip install jupyterlab`
   * _NOTE: Use either `python3` or `python` according to step 4 above_
3. [Optional] Update pip if a warning is provided typing `python3 -m pip install --upgrade pip`
4. [Optional] It is convenient to install ipykernel and to add a new kernel for this course
   1. `python3 -m pip install ipykernel`
   2. `python3 -m ipykernel install --user --name=env_intro2python1920`
   * _NOTE: This will help you maintaining a clean Python installation_
5. [Optional] If you want to improve the usability of the editor, e.g. by adding an automatic Table of Contents, install [node.js](https://nodejs.org/it/download/). In class I will tell you how to enable this functionality

## Test your system
1. Open a terminal/command prompt
2. Launch jupyter typing `jupyter-lab`
3. A web browser should open showing something like
![A screenshot of jupyter](https://github.com/andrea-vandin/IntroToPython20192020/raw/master/jupyterlab.png)
4. Click on the Python logo with name env_intro2python1920 (or on the one named Python 3)
5. Next to '[ ]:' type `print('Hello, world!')`
![Hello, world!](https://github.com/andrea-vandin/IntroToPython20192020/raw/master/HelloWorldBefore.png)
6. Click on the Run icon (the gray triangle above the editor). You should get:
![Hello, world!](https://github.com/andrea-vandin/IntroToPython20192020/raw/master/HelloWorldAfter.png)