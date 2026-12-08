# Emacs config

Personal Emacs configuration for macOS, written as a literate Org file.

- `init.el` bootstraps [straight.el](https://github.com/radian-software/straight.el),
  then loads `config.org` with `org-babel-load-file`.
- `config.org` is the configuration; it tangles to `config.el` (generated,
  not tracked).
- `straight/versions/default.el` pins every package to a commit.

See [AGENT.md](AGENT.md) for conventions and gotchas when editing.

## Installing

Built against Emacs 31 (uses the built-in tree-sitter modes and eglot).

```sh
brew install --cask emacs-app
git clone git@github.com:Andsbf/emacs.d.git ~/.config/emacs
```

The cask installs only `Emacs.app`. To run the same build from a terminal,
put a wrapper on `PATH`, e.g. `~/.local/bin/emacs`:

```sh
#!/bin/sh
exec /Applications/Emacs.app/Contents/MacOS/Emacs "$@"
```

The first start clones and builds every package, which needs `git` on `PATH`
and an ssh key that GitHub accepts. Missing tree-sitter grammars are built
then too, which needs a C compiler (Xcode Command Line Tools).

Language servers are found on `PATH`: `ruby-lsp`, `typescript-language-server`
and `gopls`.
