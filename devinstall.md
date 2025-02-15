# Installation of the Development Environment

Yangson now uses [Poetry](https://python-poetry.org/) for managing dependencies and virtual environments. This simpifies considerably the initial setup of the development environment:

1. Install Poetry, for instance using [these instructions](https://python-poetry.org/docs/#installation).

1. Clone the Yangson project in a directory of your choice:
   ```
   $ git clone git@github.com:CZ-NIC/yangson.git
   $ cd yangson
   ```

1. Install dependencies:
   ```
   $ poetry install
   ```

   It is often useful to install other YANG tools, in particular
   [pyang](https://github.com/mbj4668/pyang). To do so, use the
   following command instead:
   ```
   $ poetry install --all-extras
   ```

1. Install poetry shell plugin:
   ```
   $ poetry self add poetry-plugin-shell
   ```

1. Activate the virtual environment:
   ```
   $ poetry shell
   ```

1. Check that everything was correctly installed by running
   ```
   $ make test
   $ cd docs
   $ make doctest
   ```

1. Documentation can be built locally by running
   ```
   $ make html
   ```
   in the ``docs`` subdirectory.

See Poetry [documentation](https://python-poetry.org/docs) for further details.
