# Git

Please make really sure that your commits are correct and contain the files you expect.

## Commit messages

Please use **relevant** commit messages and don't repeat them literally if you fix a mistake in an earlier commit.

## Before push

### Perl modules

Before pushing any non-trivial changes, run

```
RELEASE_TESTING=1 make test
```
and fix any errors that show up from these tests.

# Layout (HTML/CSS)

Add/update version numbers to style sheets after changing them.
This ensure that HTML stays in sync with CSS.

``` html
<link rel="stylesheet" type="text/css" media="screen" href="/css/main.css?v=46" />
```