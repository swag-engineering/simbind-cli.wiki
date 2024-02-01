

To understand underlying problem of integrating Simbind Python package with _pytest_ let's make a sketch of ideal
scenario:

```python
# conftest.py

import pytest

from model import Model


@pytest.fixture
def model():
    return Model()
```

```python
# some_test.py

def test_something(model):
    model.input.some_prop = some_value
    break_point = model.time + 5
    while model.time < break_point:
        model.step()
    assert model.output.another_prop == another_value
```

Here we created fixture that returns _Model_ object with intention to use it in _test_something_. With single test it
works
perfectly, but you will encounter weird behaviour if you will define one more test function. The reason of this
behaviour explained in [limitations](https://github.com/swag-engineering/simbind-cli/wiki/Limitations):

- Due to nature of binding technology you can instantiate _Model_ class only once within single process, all consequent
  instances will have the same state(time, input and output props) as the first instance. If you need to instantiate
  multiple objects we recommend to do it in the separate processes.

That essentially means even though _pytest_ is designed to create a fresh _Model_ object for each test, the second test
picking up right where the first one left off. In other words, the second test inherits the _Model_'s state from the
end of the first test! To tackle this issue, you'll need to ensure that pytest not only runs each test in a new process
but also instantiates the fixture in this new process.

As for the moment we discovered two practical solutions to this problem:

- From fixture return _Model_ class and then create the object inside the test function itself:
  ```python
  # conftest.py
  
  @pytest.fixture
  def model_class():
      return Model
  ```
  ```python
  # some_test.py

  def test_something(model_class):
    model = model_class()
    ...
  ```
  To ensure that each test function runs in its own separate process, you can make use of the _pytest-xdist_ plugin.

- Another approach is to write your own _pytest_ plugin. This option provides tons of flexibility, allowing you to
  tailor
  the testing environment to your specific needs. However, be prepared to dig deep into the pytest documentation to make
  this work. The good news? We've already implemented this solution in our [Simweb Project](https://github.com/swag-engineering/simbind-cli/wiki/Simweb-Perks)!
