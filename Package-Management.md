Instructions for how to build, package and release a new version of BMTK package for Github, PyPI, Anaconda, etc.

Before making a new version make sure all required changes are in the ```develop``` branch, and it is passing tests and running the examples.


***

# Quick Instructions
## Manually

#### 1. Bumping the Version

Update the **major**, **minor**, and/or **patch** number, located in the ```__version__``` string in ```bmtk.__init__.py```. This can be done as a PR or through the Github interface. Make sure your local repo is up-to-date with the ```develop``` branch.

#### 2. Creating a Github release
* Create a release branch; in the main github page select the "branch" drop down > Select "Find or create a branch..." > create a new branch called **release/v{VERSION}**.

* In the Releases page select "Draft a new release"
  * Under "Choose a tag" enter new tag **v{VER}** and select "\+Create a new tag" 
  * For the "Target" choose the release branch created above.
  * For a title use **v{VER}**
  * Add description and change-log to descrption.
  * Click "Publish Release"

#### 3. Create and Publish PyPI package:
* Pull the latest version of bmtk develop/release branch to your local machine.
* *[optional]* Remove bmtk bmtk.egg-info/ and build/ directory if they exists (otherwise code may be static)
* Create source-distribution (\*.tar.gz) and wheels-distribution (\*.whl) packages in the dist/ directory
  ```bash
    $ python setup.py bdist_wheel sdist
  ```
* *[optional]* test by installing package locally on a separate environments:
  ```bash
    $ conda activate test-env
    $ pip install dist/bmtk-{VER}-*[whl|tar.gz]
    $ pytest ...
  ```
* *[optional]* Check the wheel package 
  ```bash
    $ check-wheel-contents dist/bmtk-*.whl
  ```
* Upload to PyPI using twine:
  ```bash
    $ python -m twine upload dist/bmtk-{VER}-*
  ```

# Automatically CI/CD

## Further Notes

