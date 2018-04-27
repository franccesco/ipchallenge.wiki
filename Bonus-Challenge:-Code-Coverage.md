## Instructions
All the challenges are written using Unit Tests, these test make sure that your code works correctly, they _should_ test _each_ line of your code, yes, _EACH_ one of them. If a line is not tested then it means that it is _not_ needed **OR** you need to write a test for that line because your test skipped it.

* Run all your test modules with the package `coverage`
```
$ pipenv run coverage run -m unittest discover tests/
................
----------------------------------------------------------------------
Ran 16 tests in 5.972s

OK
```

You can create a HTML report that will tell you if each line in your code is tested with `pipenv run coverage html`. A folder called `htmlcov` will be created where you can check the percentage of your code coverage.

* Make sure **every** line of code in your `modules` folder is being tested until you achieve a glorious **100%** of code coverage
![100% code coverage](https://i.imgur.com/zDieSBx.png)

* Register on [Coveralls.io](https://coveralls.io/) and Update your Travis-CI test to upload the coverage percentage when the tests are successful
* Your CI should run all the tests with `pipenv run coverage run -m unittest discover modules/`
* Use the python-coveralls to upload your coverage status to coveralls.io

***
## Documentation
* [**Python Coveralls.io** - coveralls.io](https://docs.coveralls.io/python)
* [**python-coveralls** - z4r](https://github.com/z4r/python-coveralls)
* [**Code Coverage** - wikipedia.org](https://en.wikipedia.org/wiki/Code_coverage)