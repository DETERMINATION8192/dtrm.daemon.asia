# dtrm.daemon.asia

DETERMINATIONの個人サイト

[https://dtrm.daemon.asia](https://dtrm.daemon.asia)

## Requirements

- Hugo
- hugo-PaperMod

## Installation

```bash
git clone --recurse-submodules https://forgejo.dtrm.daemon.asia/DETERMINATION/dtrm.daemon.asia.git
```
or
```bash
git clone https://forgejo.dtrm.daemon.asia/DETERMINATION/dtrm.daemon.asia.git
cd dtrm.daemon.asia
git submodule update --init --recursive
```

## Usage

### Create post

```bash
hugo new content content/posts/POST_NAME/index.md
```

### Preview

```bash
hugo server -D
```

### Build

```bash
hugo build
# or
hugo build -d DIST_DIR
```
