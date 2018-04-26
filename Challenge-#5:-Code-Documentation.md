**Dificulty:** :star:

**Test:** `pipenv run python -m unittest tests/test_challenge_5.py -f`

***
## Instructions
* You should always **document** your modules, classes and method definition with tripple quoted strings, following the PEP8 recomendations on **Docstrings**. To see the modules, packages, and classes that you should document try running `pydocstyle`.
```sh
$ pipenv run pydocstyle modules/
modules/__init__.py:1 at module level:
        D104: Missing docstring in public package
modules/ipinfo.py:1 at module level:
        D100: Missing docstring in public module
modules/ipinfo.py:4 in public class `IPInfo`:
        D101: Missing docstring in public class
modules/ipinfo.py:5 in public method `__init__`:
        D107: Missing docstring in __init__
modules/ipinfo.py:8 in public method `__repr__`:
        D105: Missing docstring in magic method
modules/ipinfo.py:11 in public method `__iter__`:
        D105: Missing docstring in magic method
```
* Try documenting the modules and methods that needs documentation and run the test again until it returns **OK**. Keep documenting your function, methods, classes and modules from now on.

***
## Documentation
* [**Docstrings** - python.org](https://www.python.org/dev/peps/pep-0257/#one-line-docstrings)
* [**PEP8: String Quotes** - pep8.org](http://pep8.org/#string-quotes)
* [**Python Docstrings** - pythonforbeginners.com](http://www.pythonforbeginners.com/basics/python-docstrings/)