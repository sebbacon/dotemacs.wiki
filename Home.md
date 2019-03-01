These days I just need to remind myself of the most useful packages.

First, install elpy via `package-list-packages`

Then install dependencies (e.g. `rope`, `jedi`) per hints at `M-x elpy-config`.

When working on a virtualenv, activate it with `M-x pyenv-workon`; do this automatically with the following in a `.dir-locals.el` file in the project directory:

```
((python-mode .
     ((pyvenv-workon .  "openprescribing"))))
```

I most recently did debugging with `realgud` https://github.com/realgud/realgud

I add `import pdb; pdb.set_trace()` somewhere in the code, start the tests in an emacs shell, and then run `M-x realgud-track-mode` when I see a breakpoint.

I have this in my `init.el` to load the library as and when:

```
(autoload 'realgud-track-mode "realgud" nil t)
```