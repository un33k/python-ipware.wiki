# Welcome to the python-ipware wiki!

To raise a PR:

1. Clone the repo on your system
```
git clone git@github.com:un33k/python-ipware.git
```

2. Make a branch for your fix or enhancement or new feature
```
git checkout ci; git merge main; git checkout -b feat/<somename>
```

3. Finish your code and test
```
python test
```

4. Verify syntax changes
```
bash format.sh
```

5. Commit your code, and push
```
git add .; git commit -am "reason of commit"; git push
```

6. Go to GitHub and raise a PR against the CI branch of the main repository