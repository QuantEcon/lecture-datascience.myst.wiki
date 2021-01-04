A collection of useful resources to learn about the `jupyter-book` ecosystem. 

The [Executable Book Project](https://github.com/executablebooks/) maintains the [Jupyter Book](https://github.com/executablebooks/jupyter-book) build system which introduces [MyST Syntax](https://myst-parser.readthedocs.io/en/latest/using/syntax.html) which is a new flavour of markdown that adds the concept of `directives` and `roles` from Restructured Text.

The [Jupyter Book Documentation](https://jupyterbook.org/intro.html) is usually the best place to learn about `jupyter-book` but sometimes you may need to check some documentation from the underlying components. To understand how everything is put together:

1. [Jupyter Book](https://jupyterbook.org/intro.html) is a CLI for providing a user interface, and handles much of the automatic configuration required to build using the `Sphinx` build system.
2. [Myst NB](https://myst-nb.readthedocs.io/en/latest/) handles parsing of Jupyter Notebooks
3. [Myst Parser(https://myst-parser.readthedocs.io/en/latest/) handles parsing of MyST

**GitHub Actions:**

This repository is setup to:

1. build HTML previews using `netlify` and `GitHub Actions` for PRs.
2. build HTML for `gh-pages` hosting via `GitHub Actions` when merged to `main`

The scripts are contained in `.gitub/workflows`

**Useful Links:**

1. [MyST Syntax Guide](https://myst-parser.readthedocs.io/en/latest/using/syntax.html)