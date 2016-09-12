# What happened

You may have arrived here after clicking on a rule name from a linting error
message. It was probably a rule from a plugin.

Normally, clicking on a core ESLint rule name in an error message takes you to
the [eslint.org](http://eslint.org/docs/rules/) page for that rule, so you can
learn more about it.  

But the documentation for plugin rules are not on that page, so there's no
simple way for us to link to them automatically.

This process is now handled in the [`eslint-rule-documentation`](https://github.com/jfmengels/eslint-rule-documentation) package. If you are getting sent here though, your `linter-eslint` package is out of date!

Please update `linter-eslint` from within Atom to get the latest bug fixes.