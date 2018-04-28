**Difficulty:** :star::star::star::star:

**Test:** `pipenv run python -m unittest tests/test_challenge_7.py -f`

***
## Instructions
By default, the module `ip_address` from the package `ipaddress` **raise** the exception message `'google.com' does not appear to be an IPv4 or IPv6 address`, this message is a bit long and we want to change it to a shorter one.

* Modify your exception's **arg**ument from [**Challenge #6**](https://github.com/franccesco/ipchallenge/wiki/Challenge-%236:-Catch-Exceptions) and **raise** a custom message that returns `'Invalid IP Address.'`

I do **NOT** expect you to _print_ a message, but to **raise** a custom one.

### NOTICE
Your test will **FAIL** if you receive a chained exception.

***
# Documentation
* [**args** - python.org](https://docs.python.org/3/library/exceptions.html#BaseException.args)
* [**Handling Exceptions** - python.org](https://docs.python.org/3/tutorial/errors.html#handling-exceptions)
* [**Python exception chaining** - StackOverflow.com](https://stackoverflow.com/questions/16414744/python-exception-chaining)
* [**PEP 3134 -- Exception Chaining and Embedded Tracebacks** - python.org](https://www.python.org/dev/peps/pep-3134/)
* [**Exception Attributes** - itmaybeahack.com](http://www.itmaybeahack.com/book/python-2.6/html/p02/p02c07_exceptions.html#exception-attributes)
* [**How do I raise the same Exception with a custom message in Python?** - StackOverflow.com](https://stackoverflow.com/questions/9157210/how-do-i-raise-the-same-exception-with-a-custom-message-in-python)