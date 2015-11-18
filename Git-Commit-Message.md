The git commit message should have the following format:

```
<type>(<scope/issue>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
---
<BLANK LINE>
<diff>
```

The placeholders (in < and >) need to be replaced. Line length guide needs to be used for commit, i.e. the title line has max. 50 characters and all other lines have a maximum of 72 characters.

A git diff from a sub directory is possible with the parameter ```--relative```.