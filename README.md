# homebrew-tap

Homebrew tap for [homebrewconfig](https://github.com/vincentlauriat/homebrewconfig)
— a TUI and CLI for configuring Homebrew environment variables.

## Install

```bash
brew install vincentlauriat/tap/homebrewconfig
```

Or tap first, then install:

```bash
brew tap vincentlauriat/tap
brew install homebrewconfig
```

## Formulae

| Formula | Description |
|---------|-------------|
| [`homebrewconfig`](Formula/homebrewconfig.rb) | TUI and CLI for configuring Homebrew environment variables |

## Updating a formula

For each new upstream tag `vX.Y.Z`, bump `url` and refresh `sha256`:

```bash
curl -sL https://github.com/vincentlauriat/homebrewconfig/archive/refs/tags/vX.Y.Z.tar.gz \
  | shasum -a 256
```
