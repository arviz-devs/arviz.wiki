This documents the recommended procedure for creating a new release of ArviZ. Each of the following steps should be executed in order:

1. Create branch for release, and check out this branch.

1. Ensure that the example notebooks in `docs/source/notebooks` run without error. 

1. Increment the version number and update changelog sections (also make sure there are no repeated entries...). 
    * This is currently located in `arviz\__init__.py`. _Optional: increment versions of external dependencies in `.azure-pipelines/azure-pipelines-external.yml`_

1. Install for local development (with new version number), and run tests:

    ```bash
    python setup.py develop
    pytest arviz/tests
    ```

1. Test that it installs with `pip`:

    * create test virtual environment (virtualenv)
    * activate virtualenv
    * install to virtualenv with `pip arviz/`
    * deactivate and delete virtualenv

1. Push branch to GitHub and confirm TravisCI test pass. 

1. Merge into master.

1. Draft a new release using github https://github.com/arviz-devs/arviz/releases


1. Release on PyPI using Twine:

    ```bash
    python setup.py sdist bdist_wheel
    twine upload dist/*
    ```
    (note it might have to be `twine upload dist/arviz0.3.*` or similar if you have done this before)
    (note you may need to install twine with pip)


1. Install new version from PyPI and `python -c 'from arviz import *'`.

1. Announce the good news on twitter!

Other notes
* Zenodo should generate a DOI. The integration is currently active through @canyon289's Zenodo account


