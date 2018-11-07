# First Of All:

## Check if you have the latest Python version:

```
veggero@yara:~$ python3 -V
Python 3.6.6
```

If you do NOT have python 3, please refer to the [python documentation](https://www.python.org/downloads/).

Any version past 3.6 is also compatible.

# Option A: Using pip

## Check if you have pip:

```
veggero@yara:~$ pip3 -V
pip 9.0.1 from /usr/lib/python3/dist-packages (python 3.6)
```

If you do NOT have pip, please refer to the [python documentation](https://pip.pypa.io/en/stable/installing/).

## Download the package using pip

```
veggero@yara:~$ pip3 install tytg
Collecting tytg
[...]
```

If you run in any error during this step, feel free to open an issue.

# Option B: Installing manually from Github

## Clone the repository:

```
veggero@yara:~/Downloads$ git clone https://github.com/veggero/tytg.git
Cloning into 'tytg'...
[...]
```

## Install the package using the setup script:

```
veggero@yara:~/Downloads/$ cd tytg/
veggero@yara:~/Downloads/tytg$ python3 setup.py install --user
```

I receive one warning and one error during this step. The module seem working anyway. If it doesn't for you, feel free to open an issue on Github.

# The End:

## Check if it's actually working

```
veggero@yara:~$ python -m tytg
usage: tytg.py [-h] [--back-label TEXT] [--standard-message TEXT] root [token]
tytg.py: error: the following arguments are required: root
```