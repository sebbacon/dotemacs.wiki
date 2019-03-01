These days I just need to remind myself of the most useful packages.

First, install elpy via `package-list-packages`

Then install dependencies (e.g. `rope`, `jedi`) per hints at `M-x elpy-config`.

When working on a virtualenv, activate it with `M-x pyenv-workon`; do this automatically with the following in a `.dir-locals.el` file in the project directory:

```
((python-mode .
     ((pyvenv-workon .  "openprescribing"))))
```