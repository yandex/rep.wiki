1. nosetests tests
2. update versions: `__version__` in `__init__.py`
3. update `.rep_version` for docker versions
4. update version in Dockerfile (branch master)
5. add new libraries into README.md
6. check requirements.txt if new libraries/dependencies should be added
7. update docs, 
``` cd docs/ && make html ```
push them to branch gh-pages
8. make a tag for `master` and for `docker`
9. minimally check the docker container