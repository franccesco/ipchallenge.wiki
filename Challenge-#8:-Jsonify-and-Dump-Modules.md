**Difficulty:** :star::star::star:

**Test:** `pipenv run python -m unittest tests/test_challenge_8.py -f`

***
## Instructions
* Write a method called `jsonify` that accepts no arguments. It should **dump** a json string with the `self.ip_data` contents.
* Write a method called `to_file` that requires **one** argument, this argument will be used to dump a jsonified string using your previous method into a text file.
* Modify your `jsonify` method and implement an **optional** argument called `indent` to indent and format your jsonified output string. Implement this option into your method `to_file` as well. The `indent` method should be entirely optional and if it is not passed then it should **not** indent _at all_, not even add new lines.

***
## Documentation
* [**Working With JSON Data in Python** - realpython.com](https://realpython.com/python-json/)
* [**JSON** - python-guide.org](http://docs.python-guide.org/en/latest/scenarios/json/)
* [**JSON encoder and decoder** - python.org](https://docs.python.org/3/library/json.html)
* [**Reading and Writing Files** - python.org](https://docs.python.org/3.6/tutorial/inputoutput.html#reading-and-writing-files)