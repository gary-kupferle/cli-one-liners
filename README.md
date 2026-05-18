# git-cheatsheet

Tech one-liners

## npm

####

```bash
# When `npm ci` fights you, force npm to re-evaluate the tree when `npm ci` is failing but
you've tried:
#    - Deleting node_modules and package-lock.json
#    - Re-running `npm install` and then `npm ci`
$ npm install --package-lock-only
```

## Maven

```bash
#### Maven taking too long and you need a quick, not-final build
$ mvn install -Dmaven.test.skip=true
```
