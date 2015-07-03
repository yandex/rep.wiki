1. nosetests tests
2. update versions: `__version__` in `__init__.py`
3. update docs, 
``` cd docs/ && make html ```
push them to branch gh-pages
4. check requirements.txt if new libraries/dependencies should be added
5. make a tag for `master` and for `docker`
6. minimally check the docker container
7. update version in Dockerfile (branch master)
8. add new libraries into README.md