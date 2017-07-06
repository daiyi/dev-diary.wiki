# CLJS DevTools

# Dirac DevTools

- maintains a set of patches rolling on top of Chrome DevTools
    + adding ClojureScript support
- [installation instructions](https://github.com/binaryage/dirac/blob/master/docs/installation.md)

## Setup for Linux

install locally because

>Chrome Canary is currently not available on the Linux platform.

### Browser

- see dirac [releases](https://github.com/binaryage/dirac/releases)
    + download specific Chromium version
    + install Dirac extension locally from zip

### Project

- set dependency
    + specific version
        * best practice

        `:dependencies [[binaryage/dirac "1.2.12"]]`
    + latest released version
        * only if you using Chrome Extension (automatical updates)

        `:dependencies [[binaryage/dirac "<DIRAC-VERSION>"]] ;; Use Clojars version`

        `:dependencies [[binaryage/dirac "RELEASE"]]`
- [example project](https://github.com/binaryage/dirac-sample)

# re-frame trace