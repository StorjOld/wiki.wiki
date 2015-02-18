# Summary

The Storj team has a highly diverse skillset and hails from countries around the world. The Storj teams prides itself on deploying software that is soundly built and takes user experience to heart. Because of this, all developers looking to make technical contributions to Storj should strive to create very clean, well-tested and well-commented code.  

## Contributor License Agreement
Before considering or examining any code submissions, all potential contributors are required to sign the Storj [Contributor License Agreement](http://storj.io/cla). Questions regarding this CLA should be directed to [hello@storj.io](mailto:hello@storj.io).

## Languages
Storj is primarily a Python house, but we also have a growing C/C++ codebase in the form of binary extensions and (potentially) [Cython](http://cython.org/). Developers wishing to make core contributions to the Storj platform should be highly competent in one or more of these languages. While this contribution document will focus primarily on Python considerations, similar concerns should be kept in mind for any contributed C or C++ code.

All Python code must follow [PEP8 style guidelines](http://www.google.com/#q=pep8). Python packages should be self-contained, easily re-deployable and have all dependencies in a corresponding [`setup.py` file](https://docs.python.org/2/distutils/setupscript.html). Do not use a `requirements.txt` file.

For an example repository that displays many of the desired styles and configurations discussed in this document, please see [file-encryptor](https://github.com/storj/file-encryptor).

[Flask](http://flask.pocoo.org/) has been the microframework of choice for traditional web-facing applications, however we will likely move over to [Twisted](https://twistedmatrix.com/trac/) and [Twisted Klein](http://klein.readthedocs.org/en/latest/) in the near future to take advantage of its asynchronous, non-blocking nature.

### What About Front-End Development?
For contributions to forward-facing websites, visualizations and web applications, developers should be highly competent with HTML5, CSS/SASS and vanilla JavaScript. As far as frameworks are concerned, we've preferred EmberJS in the past, though are open to well-architected AngularJS tools.

## Stack

For traditional serving, we primarily use [NGINX](http://nginx.org/). For database 