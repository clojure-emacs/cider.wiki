The canonical way to install cider is using `package.el`, but you can choose other possibilities available for your emacs/operating system.

- [Prerequisites](#prerequisites)
- [Via package.el](#via-packageel)
- [Via el-get](#via-el-get)
- [Gentoo distribution] (#gentoo-distribution)
- [Manual](#manual)
- [Emacs Prelude](#emacs-prelude)
- [Emacs Live](#emacs-live)

### Prerequisites

You'll need to have Emacs installed (preferably the latest stable
release). If you're new to Emacs you might want to read
[this tutorial](http://clojure-doc.org/articles/tutorials/emacs.html),
dedicated to setting up Emacs for Clojure development, first.

#### Upgrading from nrepl.el

Before installing CIDER make sure you've removed the old `nrepl.el`
package and all packages that depend on it. Use only packages updated to work with CIDER!

You'll also need to adjust your config accordingly, as most settings
were renamed in CIDER. Consult the [Configuration](#configuration) section of the
README for more details.

#### Upgrading from clojure-test-mode

CIDER 0.7 ships a replacement for the deprecated `clojure-test-mode` called `cider-test`.
Please, make sure you've uninstalled `clojure-test-mode` if you're using CIDER 0.7 as `clojure-test-mode`
sometimes interferes with CIDER's REPL initialization.

### Via package.el

`package.el` is the built-in package manager in Emacs.

`CIDER` is available on two major `package.el` community
maintained repos -
[MELPA Stable](http://melpa-stable.milkbox.net) and
[MELPA](http://melpa.milkbox.net).

Be aware that at the time of this writing neither of these repositories have TLS enabled, and installing packages from them cannot be done securely.

You can install `CIDER` with the following command:

<kbd>M-x package-install [RET] cider [RET]</kbd>

or by adding this bit of Emacs Lisp code to your Emacs initialization file(`.emacs` or `init.el`):

```el
(unless (package-installed-p 'cider)
  (package-install 'cider))
```

If the installation doesn't work try refreshing the package list:

<kbd>M-x package-refresh-contents [RET]</kbd>

Keep in mind that MELPA packages are built automatically from
the `master` branch, meaning bugs might creep in there from time to
time. Never-the-less, installing from MELPA is the recommended way of
obtaining CIDER, as the `master` branch is normally quite stable and
"stable" (tagged) builds are released somewhat infrequently.

With the most recent builds of Emacs, you can pin CIDER to always
use MELPA Stable by adding this to your Emacs initialization:

```el
(add-to-list 'package-pinned-packages '(cider . "melpa-stable") t)
```

**CIDER has deps (e.g. `queue`) that are only available in the
  [GNU ELPA repository](https://elpa.gnu.org/). It's the only repository enabled
  by default and you should not disable it!**

### Via el-get

[el-get](https://github.com/dimitri/el-get) is another popular package manager for Emacs.
If you're an el-get user just do <kbd>M-x el-get-install</kbd>.

### Gentoo Distribution

On `Gentoo` `CIDER` can be installed using [gs-elpa tool](https://github.com/jauhien/gs-elpa). Just add `gnu-elpa` and `melpa-stable` repos (if they are still not added) and emerge `CIDER` as normal package:

```
layman -a gnu-elpa
layman -a melpa-stable
emerge -va app-emacs/cider
```

If you need the latest git version, install package from `melpa` overlay instead of `melpa-stable`. Consult the [documentation](https://wiki.gentoo.org/wiki/GNU_Emacs#Additional_elisp_packages) in case of any questions.

### Manual

You can install `CIDER` manually by placing `CIDER` on your `load-path`
and `require`ing it. Many people favour the folder `~/.emacs.d/vendor`:

```el
(add-to-list 'load-path "~/emacs.d/vendor")
(require 'cider)
```

Keep in mind that `CIDER` depends on `clojure-mode`, `dash.el` and
`pkg-info` so you'll have to install them as well.

### Emacs Prelude

`CIDER` comes bundled in
[Emacs Prelude](https://github.com/bbatsov/prelude). If you're a
Prelude user you can start using it right away.

### Emacs Live

`CIDER` comes bundled in
[Emacs Live](https://github.com/overtone/emacs-live). If you're using
Emacs Live you're already good to go.
