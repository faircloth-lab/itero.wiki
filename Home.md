# Preparing itero release

* Commit all changes to repo.  Merge into master.
* Be sure to update `__version__` in [init.py](https://github.com/faircloth-lab/itero/blob/master/itero/__init__.py)
* Tag release and push tags to github

    ```bash
    git tag -a v1.0.x -m 'itero version 1.0.x'
    git push origin v1.0.x
    ```
* Update meta.yaml for bioconda (in itero branch of `~/git/bionconda-recipes`).  Specifically, change:

     ```
     {% set version = "1.0.0" %}
     ```

* And also change the sha256 value to the new tarball
* Run CircleCI tests locally

    ```
    cd ~/git/bionconda-recipes
    circleci build
    ```
* If test pass, commit changes to the itero branch
* Push itero branch to origin
* Make pull request
