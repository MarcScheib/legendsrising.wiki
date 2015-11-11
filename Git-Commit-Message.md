The git commit message should have the following format:

```
[<ISSUE NUMBER>] <MODULE>: <SHORT DESCRIPTION IN IMPERATIVE>

<Optional REASON: why is this commit necessary>

<MESSAGE: what does this commit change>

---

<GIT DIFF: git diff HEAD --stat=73>
```

The placeholders (in < and >) need to be replaced. Line length guide needs to be used for commit, i.e. the title line has max. 50 characters and all other lines have a maximum of 72 characters.

A git diff from a sub directory is possible with the parameter ```--relative```.