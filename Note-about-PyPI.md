# PyPI

This project collects metadata about registered packages in the Python Package Index (PyPI) registry for Python packages.

## Python Package Index

- [PyPI](https://pypi.org/help/) (pronounced "pie pea eye") is the official registry for Python projects.

- It is maintained by Python Packaging Authority (PyPA) and powered by [warehouse](https://warehouse.readthedocs.io/).

- It offers an [API](https://warehouse.readthedocs.io/api-reference/) for collecting project metadata.

## Data

### Registry Data

PyPI hosts [metadata](https://packaging.python.org/tutorials/packaging-projects/) about registered projects such as:
- Name
- URL
- Author/Author Email
- Maintainer/Maintainer Email
- Summary / Description
- Releases
- [Classifiers](https://pypi.org/classifiers/)
  - Targeted Audience
  - Project Development Status
  - License
  - Topics
  - Etc.

### Download Statistics

Download statistics for PyPI were [deprecated](https://mail.python.org/pipermail/distutils-sig/2013-May/020855.html), but revived through [pepy](https://github.com/psincraian/pepy).

### (Reverse) Dependency Graph

Dependencies are not available given that Python supports non deterministic dependencies (see [Ingram 2018](https://dustingram.com/articles/2018/03/05/why-pypi-doesnt-know-dependencies/)).

- Related issues
  - [GitHub approach](https://help.github.com/en/articles/listing-the-packages-that-a-repository-depends-on)
  - [librariesio/bibliothecary#415](https://github.com/librariesio/bibliothecary/issues/415)
  - [pypa/warehouse#474](https://github.com/pypa/warehouse/issues/474)
  - [pypa/warehouse#789](https://github.com/pypa/warehouse/issues/789)

In summary, there are various approaches and work towards a better solution, but it is work in progress.
