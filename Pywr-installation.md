Welcome to the oa-pywr wiki!

# Pywr installation on Windows

The Pywr instructions on how to install on Windows is somewhat limited. Here are the "normal" steps:

1. [Download GLPK](http://ftp.gnu.org/gnu/glpk/glpk-4.65.tar.gz) and unzip to a final location (e.g., `C:\glpk-4.65`). Note to use v4.65, not v5.0
2. Add GLPK binary location (e.g., `C:\glpk-4.65\w64`) to system path.
3. Set up and activate your Python environment using Python 3.8 (Pywr used to not work with Python 3.9)
4. Install Pywr with `pip install pywr`