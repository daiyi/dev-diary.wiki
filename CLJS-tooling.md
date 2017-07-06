# Dirac DevTools

- maintains a set of patches rolling on top of Chrome DevTools
    + adding ClojureScript support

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
        * normally best practice
    + latest released version
        * only if you use Chrome Extension (automaticall updates)
```
:dependencies [[binaryage/dirac "<DIRAC-VERSION>"]] ;; Use Clojars version
;; or 
:dependencies [[binaryage/dirac "RELEASE"]]
```