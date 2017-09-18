## Testing on PyPI:

1. Upload

    ```
    python setup.py sdist upload -r pypitest
    ```


2. Test Install.  To grab the extras needed for viz and running tests, I used:

    ```
    pip install --extra-index-url https://testpypi.python.org/pypi postman_problems[viz,test]
    ```


## Uploading to PyPI

    `.pypirc` is configured in `$HOME` to point to proper URL

    ```
    python setup.py sdist upload -r pypi
    ```

## Downloading from PyPI

Simple (base) install

    ```
    pip install postman_problems
    ```

Full install w viz and test dependencies

    ```
    pip install postman_problems[viz,test]
    ```