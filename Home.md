How to deploy to pypi:

Pypi account is info@n.io

1. Modify setup.py to increase the version number.
2. `python setup.py sdist upload -r pypitest`   # Deploy to pypi test https://testpypi.python.org/pypi?%3Aaction=pkg_edit&name=nio-cli
2. `python setup.py sdist upload -r pypi`


If you haven't done this before, then you'll first need to create a .pypirc config file. That is explained here:
http://peterdowns.com/posts/first-time-with-pypi.html

