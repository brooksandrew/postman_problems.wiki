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