1. nosetests tests
2. update versions: `__version__` in `__init__.py`
3. update version.rep for docker versions
3. update version in Dockerfile (branch master)
4. add new libraries into README.md
5. check requirements.txt if new libraries/dependencies should be added
6. update docs, 
``` cd docs/ && make html ```
push them to branch gh-pages
7. make a tag for `master` and for `docker`
8. minimally check the docker container