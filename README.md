# test-repo-with-nested-git

This is a test repo. 

I'll now do the following:

- commit this change & push to prove the remote works.

## Creating an untracked folder

```bash
mkdir nested_repo
cd nested_repo
git init
touch test.txt
git add test.txt
git commit -m "add test.txt in nested_repo"
```

... and then seeing if this goes up to the og remote.

Result: failed as expected.
![terminal](image.png)