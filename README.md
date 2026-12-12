# determination.site

DETERMINATIONの個人サイト

<https://determination.site>

## Requirements

- Hugo
- hugo-PaperMod

## Installation

```bash
git clone --recurse-submodules https://forgejo.determination.site/DETERMINATION/determination.site.git
```
or
```bash
git clone https://forgejo.determination.site/DETERMINATION/determination.site.git
cd determination.site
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
