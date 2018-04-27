# Requirements
You will need the following toolset:
* **Python 3:** Latest and stable installation
* **Pip**
* **Pipenv**

***
# Setting up the environment
## Fork and Clone the repository
```bash
$ git clone git@github.com:your_forked_repo/ipchallenge.git
```

## Install Pipenv
Pipenv will install a virtual environment and will aid us to manage our packages.
```bash
$ pip install pipenv
```

## Install the project dependencies
This will install the project requirements and development requirements.

```bash
pipenv install -d
```

***

# Starting The Challenges
Challenges are inside the folder `test`, they're **[Unit Tests](http://www.diveintopython3.net/unit-testing.html)**, these tests will _fail_ if you haven't met the requirements for making them _pass_, let's start with the first one, shall we?

## First test howto
Now that we have set up our environment, we will start the first challenge and I'll teach you how to pass the test (this one's a freebie). Open your terminal and head to the project's root folder.
```
.
├── LICENSE
├── Pipfile
├── Pipfile.lock
├── README.md
└── tests
    ├── test_challenge_10.py
    ├── test_challenge_1.py
    ├── test_challenge_2.py
    ├── test_challenge_3.py
    ├── test_challenge_4.py
    ├── test_challenge_5.py
    ├── test_challenge_6.py
    ├── test_challenge_7.py
    ├── test_challenge_8.py
    └── test_challenge_9.py
```

On the root folder we will invoke Python with a special module called `unittest` and point it to our first challenge: `test_challenge_1.py`. Don't forget to run python with `pipenv run`!
```
$ pipenv run python -m unittest tests/test_challenge_1.py -f
F
======================================================================
FAIL: test_create_module_folder (tests.test_challenge_1.TestModules)
Test the project architecture
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/franccesco/workspace/iptest/tests/test_challenge_1.py", line 19, in test_create_module_folder
    msg="Directory 'modules' is missing")
AssertionError: False is not true : Directory 'modules' is missing

----------------------------------------------------------------------
Ran 1 test in 0.000s

FAILED (failures=1)
```

Aaand, we **fail** already, but this is expected. Each challenge will have instructions that will guide you on how to make a test _pass_, additionally a failing test will have a _message_ for you, and you should keep an eye on those messages because their very useful hints and sometimes will often give you the answers.

## Making a test pass
We have to read the failing message first:
```
AssertionError: False is not true : Directory 'modules' is missing
```

The first test is about project structure. we will have a very simplistic project structure which will consist of only a folder where we will be writing our project's modules. It seems that the directory **modules** is missing, we have to create it and then run our test again:

```
$ mkdir modules
$ pipenv run python -m unittest tests/test_challenge_1.py -f
-- SNIP --
AssertionError: False is not true : The file __init__.py was not found in'modules/'
-- SNIP --
```
Now the test is not complaining about the folder modules, it's even aware of its existence, it is now complaining that it cannot find the file `__init__.py` under the `modules` directory. Let's also fix this:
```
$ touch modules/__init__.py
$ pipenv run python -m unittest tests/test_challenge_1.py -f
-- SNIP --
AssertionError: False is not true : The file ipinfo.py was not found in'modules/'
-- SNIP --
```
Now let's create the file `ipinfo.py` and re-run the test:
```
$ touch modules/ipinfo.py
$ pipenv run python -m unittest tests/test_challenge_1.py -f
.
----------------------------------------------------------------------
Ran 1 test in 0.000s

OK
```

Victory! You passed the first test! This is how you will know that you pass the test. Be aware that you can pass a test without knowing what you are actually doing, I encourage you to go ahead and research about the subject and educate yourself, you're the only one that stops you from being an awesome developer.