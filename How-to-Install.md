quizmake should be installed from PyPi using Pip3 (the name is `quizmake`).

Typically, one installs using pip as follows:

```
>>> python3 -m pip install quizmake
```

You need Python 3.7 or above.

To confirm that quizmake is installed, you can call it without any parameters:

```
python3 -m quizmake
```

to which you should get

```
usage: __main__.py [-h] [--export-gift FILENAME] [-v] tokens questions
__main__.py: error: the following arguments are required: tokens, questions
```

Alternatively, if you want to develop with it, you can use:

```
>>> pip3 install -e .
```