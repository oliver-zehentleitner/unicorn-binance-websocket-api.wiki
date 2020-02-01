```
python3 -m pip install sphinx
python3 -m pip install python-docs-theme-technopathy
python3 -m pip install recommonmark
```

```
cd sphinx
make html -d
```

```
rm -r ../docs
mv build/html ../docs
```