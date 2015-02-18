# Summary

The Storj team has a highly diverse skillset and hails from countries around the world. The Storj teams prides itself on deploying software that is soundly built and takes user experience to heart. Because of this, all developers looking to make technical contributions to Storj should strive to create very clean, well-tested and well-commented code.

*Note: This document is a work-in-progress and will be expanded with more details over time.*  

## Contributor License Agreement
Before considering or examining any code submissions, all potential contributors are required to sign the Storj [Contributor License Agreement](http://storj.io/cla). Questions regarding this CLA should be directed to [hello@storj.io](mailto:hello@storj.io).

## Languages
Storj is primarily a Python house, but we also have a growing C/C++ codebase in the form of binary extensions and (potentially) [Cython](http://cython.org/). Developers wishing to make core contributions to the Storj platform should be highly competent in one or more of these languages. While this contribution document will focus primarily on Python considerations, similar concerns should be kept in mind for any contributed C or C++ code.

For an example repository that displays many of the desired styles and configurations discussed in this document, please see [file-encryptor](https://github.com/storj/file-encryptor).

### What About Front-End Development?
For contributions to forward-facing websites, visualizations and web applications, developers should be highly competent with HTML5, CSS/SASS and vanilla JavaScript. As far as frameworks are concerned, we've preferred EmberJS in the past, though are open to well-architected AngularJS tools.

## Stack

For traditional serving, we primarily use [NGINX](http://nginx.org/). For database considerations, we've been using MySQL (currently for storing data related to farmer contracts) and MongoDB (for logging data). However, on our path to simplification, we are considering embedded database technologies such as [RocksDB](http://rocksdb.org/).

## Code Style

All Python code must follow [PEP8 style guidelines](http://www.google.com/#q=pep8). Python packages should be self-contained, easily re-deployable and have all dependencies in a corresponding [`setup.py` file](https://docs.python.org/2/distutils/setupscript.html). Do not use a `requirements.txt` file.

Short strings should use single quotes instead of double quotes. Double quotes should generally only be used for multi-line comments or to encapsulate a string that has single quotes within it.

C/C++ code should follow Mozilla's [guidelines](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Coding_Style#C.2FC.2B.2B_practices).

## Code Isolation

You should be extremely familiar with dependency isolation using [virtual environments](http://docs.python-guide.org/en/latest/dev/virtualenvs/). This is important for being able to test your code properly.

## Comments and Docstrings

All code must be thoroughly commented. You should include the `MIT License` at the beginning of your file (with your name, Storj and the current year). Please use [Sphinx-style docstrings](http://thomas-cokelaer.info/tutorials/sphinx/docstring_python.html) for your classes and methods. At a very minimum, in addition to a basic description of your class or method, you should describe each parameter and parameter type. Where possible, you should also describe what is returned from a method and the type of data returned.

An example with the desired commenting style is available [here](https://github.com/Storj/file-encryptor/blob/master/file_encryptor/convergence.py).

## Testing

Everything must be tested. We strive for 100% code coverage wherever possible (and sane). Write unit tests and integration tests and test edge cases and various permutations to ensure your code is robust.

All pull requests must both pass existing tests in a repository and come with additional tests that meet the above requirements. Anything but the most trivial pull requests will be rejected if there are no associated tests or poorly formatted tests.

For Python, we primarily use [PyTest](http://pytest.org/latest/). Please see this [example setup.py file](https://github.com/Storj/file-encryptor/blob/master/setup.py) to see how we setup PyTest. Ensure PyTest also checks PEP8 compliance for your contributions.

For C/C++, we are more flexible in regards to testing frameworks, however test coverage should still be high, thorough and all tests should [run on Travis CI](https://github.com/storj-jp/chizer).

For continuous integration, we use [TravisCI](https://travis-ci.org/) and also track coverage using [Coveralls](http://coveralls.io). Your tests need to be able to run and pass on Travis CI for your pull request to be accepted.

Test suites should be written efficiently and minimize redundant code. Please follow the best practices for PyTest or your selected test suite.

## Frameworks

[Flask](http://flask.pocoo.org/) has been the microframework of choice for traditional web-facing applications, however we will likely move over to [Twisted](https://twistedmatrix.com/trac/) and [Twisted Klein](http://klein.readthedocs.org/en/latest/) in the near future to take advantage of its asynchronous, non-blocking nature.

