Configuration Files
===================

> **Note:** This repository is a **personal fork** of
> [**bahamas10/dotfiles**](https://github.com/bahamas10/dotfiles). It has been
> customized to fit my own workflow and use case. For the original, unmodified
> version, please visit the [upstream repository](https://github.com/bahamas10/dotfiles).

My custom config files and rcs, based on and customized from the original
[`bahamas10/dotfiles`](https://github.com/bahamas10/dotfiles) project.

Installation
------------

Inside the repository you can run `install` to place the configs in `~`.
This will symlink them from the repository, so you can easily update with `git
pull`.

This also does some basic setup that you may or may not want, ie `bics` and
`vim-plug` are setup, as well some defaults for Mac OS X or Linux.

```
$ make install
```

Development
-----------

Make sure the code passes the style checks with:

```
$ make check
```

Fork Notes
----------

This is a personal fork maintained at
[`gdellis/mydotfiles`](https://github.com/gdellis/mydotfiles). Changes from the
upstream project include tweaks tailored to my own preferences and environment.
If you are looking for the canonical dotfiles, please refer to
[bahamas10/dotfiles](https://github.com/bahamas10/dotfiles).
