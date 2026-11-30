---
last_commit_released: 1856206bc37471aafce58df17f07fa940138f9e3
include:
  - ../../Directory.Build.props
depends_on:
  - ../Ranvier.BAREWire/
updaters:
  - xml:
      file: Ranvier.BAREWire.Query.fsproj
      selector: /Project/PropertyGroup/Version
---

# Changelog

This changelog is generated from conventional commits by [EasyBuild.ShipIt](https://github.com/easybuild-org/EasyBuild.ShipIt).

## 0.2.0 - 2026-11-30

### ⚡ Performance Improvements

* *(barewire)* Guard correlation waiter identity, optimize list and Tell encoding, and bump Ranvier to 0.2.7 (#9) ([1094458](https://github.com/ranvier-org/Ranvier.BAREWire/commit/109445882d1eb166462ee3bdc9a8586bd51d7c82))

### 🔗 Dependencies

* `src/Ranvier.BAREWire` updated to 0.2.0

<strong><small>[View changes on Github](https://github.com/ranvier-org/Ranvier.BAREWire/compare/af7a10916e6ec14ea56c5b939e62a92113ab199e..1856206bc37471aafce58df17f07fa940138f9e3)</small></strong>

## 0.1.2 - 2026-11-27

### 🐞 Bug Fixes

* *(pack)* Remove Fable.Core dependency and upgrade to Ranvier 0.2.4 (#5) ([af7a109](https://github.com/ranvier-org/Ranvier.BAREWire/commit/af7a10916e6ec14ea56c5b939e62a92113ab199e))

### 🔗 Dependencies

* `src/Ranvier.BAREWire` updated to 0.1.2

<strong><small>[View changes on Github](https://github.com/ranvier-org/Ranvier.BAREWire/compare/83409dd875c4107d4b8ca949c8e5bc486a6ebb09..af7a10916e6ec14ea56c5b939e62a92113ab199e)</small></strong>

## 0.1.1 - 2026-11-23

### 🐞 Bug Fixes

* *(deps)* Align Ranvier 0.2.1 and fickl 0.12.0 ([83409dd](https://github.com/ranvier-org/Ranvier.BAREWire/commit/83409dd875c4107d4b8ca949c8e5bc486a6ebb09))

### 🔗 Dependencies

* `src/Ranvier.BAREWire` updated to 0.1.1

<strong><small>[View changes on Github](https://github.com/ranvier-org/Ranvier.BAREWire/compare/4af973885ab208076fa57394ba0da0ad6ab6f744..83409dd875c4107d4b8ca949c8e5bc486a6ebb09)</small></strong>

## 0.1.0 - 2026-11-16

### 🚀 Features

* Initialise Ranvier.BAREWire ([4af9738](https://github.com/ranvier-org/Ranvier.BAREWire/commit/4af973885ab208076fa57394ba0da0ad6ab6f744))

### 🔗 Dependencies

* `src/Ranvier.BAREWire` updated to 0.1.0
