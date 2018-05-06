**Dificulty:** :star::star::star:

**Test:** `pipenv run python -m unittest tests/test_challenge_4.py -f`

***
## Instructions
- [ ] Change the object representation of your class to return `Geolocation information of IP_ADDR` where **`IP_ADDR`** is equal to the IP address of the requested JSON data stored in `self.ip_data`
- [ ] Create a iterable method that allows iteration in your class. **For** every **key and value** stored in the dictionary `self.ip_data` you should **yield** a `(key, value)` tuple, e.g: `('ip', '8.8.8.8')`. This way you should be able to _yield_ a generator.

***
## Documentation
* [**Data model** - python.org](https://docs.python.org/3/reference/datamodel.html#object.__repr__)
* [**Classes & Iterators** - diveintopython3.net](http://www.diveintopython3.net/iterators.html#a-fibonacci-iterator)
* [**Iterating over dictionaries using 'for' loops** - StackOverflow.com](https://stackoverflow.com/questions/3294889/iterating-over-dictionaries-using-for-loops)
* [**Dictionaries** - python.org](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)
* [**Dictionaries: Looping Techniques** - python.org](https://docs.python.org/3/tutorial/datastructures.html#looping-techniques)
* [**The Python yield keyword explained** - pythontips.com](https://pythontips.com/2013/09/29/the-python-yield-keyword-explained/)
* [**What does the “yield” keyword do?** - StackOverflow.com](https://stackoverflow.com/questions/231767/what-does-the-yield-keyword-do/31042491#31042491)