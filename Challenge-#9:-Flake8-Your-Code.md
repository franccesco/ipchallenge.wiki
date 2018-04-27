**Difficulty:** :star:

**Test:** `pipenv run python -m unittest tests/test_challenge_9.py -f`

***
## Instructions
* Run flake8 to ensure that your code complies with the [PEP8](https://www.python.org/dev/peps/pep-0008/) standard: `pipenv run flake8 modules/`, correct every issue that your code has, such as long lines, spacing, tabs instead of spaces, comments, etc.
* Install a **git pre-commit hook** with flake8, this way, you won't be able to commit your code if it has PEP8 issues.

Run the test again if you have completed all the steps above.

## Run the extra mile
> Pylint is a tool that checks for errors in Python code, tries to enforce a coding standard and looks for code smells. It can also look for certain type errors, it can recommend suggestions about how particular blocks can be refactored and can offer you details about the code’s complexity.

Run pylint, read the output and **try** to achieve a :one::zero: score. This one is not _required_, but you should strive to improve your code.

This is my result, can you do it too?
```bash
$ pipenv run pylint modules/
No config file found, using default configuration

--------------------------------------------------------------------
Your code has been rated at 10.00/10 (previous run: 10.00/10, +0.00)
```

***
## Documentation
* [**PEP 8 — Simplified PEP8** pep8.org](http://pep8.org/)
* [**PEP 8 -- Style Guide for Python Code** - python.org](https://www.python.org/dev/peps/pep-0008/)
* [**Flake8 pre-commit hook** pycqa.org](http://flake8.pycqa.org/en/latest/user/using-hooks.html)