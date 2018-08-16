1. Merge your branch (or several branches) into `release-candidate`:

```bash
git checkout release-candidate && git pull --ff-only
git merge --no-ff origin/<JIRA-ID>
```

2. Prepare and release the build:

```bash
mvn release:prepare
mvn release:perform
```
3. Merge `release-candidate` branch into master:

```bash
git checkout master && git pull --ff-only
git merge release-candidate
git push origin master
```