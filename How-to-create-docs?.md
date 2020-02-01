```
python3 -m pip install sphinx
python3 -m pip install python-docs-theme-technopathy
```

```
cd sphinx
make html -d
```

```
rm ../docs -r
mv build/html ../docs
```