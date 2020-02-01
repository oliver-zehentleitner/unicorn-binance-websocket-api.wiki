## Install dependencies:
```
python3 -m pip install sphinx
python3 -m pip install python-docs-theme-technopathy
python3 -m pip install recommonmark
```
## Create new docs
```
cd ./sphinx
make html -d
```
## Update docs
```
rm -r ../docs
mv build/html ../docs
```