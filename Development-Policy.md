# Git

Please make really sure that your commits are correct and contain the files you expect.

## Before push

### Perl modules

Before pushing any non-trivial changes, run

```
RELEASE_TESTING=1 make test
```

and fix any errors that show up from these tests.
