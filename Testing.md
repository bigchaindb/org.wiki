# pytest

A [pytest note](https://pytest.org/dev/plugins.html) about the practice of importing "stuff" from a `conftest.py` module:

> **Note**
>
> If you have conftest.py files which do not reside in a python package directory (i.e. one containing an __init__.py) then “import conftest” can be ambiguous because there might be other conftest.py files as well on your PYTHONPATH or sys.path. It is thus good practise for projects to either put conftest.py under a package scope or to never import anything from a conftest.py file.


ref: https://pytest.org/dev/plugins.html