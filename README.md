# Souls in Development — Homebrew tap

```sh
brew install Souls-in-Development/tap/creature
```

## Formulae

| Formula | What |
|---|---|
| `creature` | [creature](https://github.com/Souls-in-Development/creature) — a living terminal that runs its own model |

`creature` is pre-v1 and wants willing guinea pigs. Read the
[disclosure](https://github.com/Souls-in-Development/creature#readme) before you install it.

### Requirements

Apple Silicon, macOS 14+. The formula refuses to install on Intel rather than letting you find
out at first generation — MLX is Metal-only and there is no x86_64 build.

### A note on the bottle

This formula installs a pre-built binary rather than building from source, against Homebrew's
grain. MLX-Swift's Metal shaders cannot be compiled by SwiftPM on the command line, so a source
build needs full Xcode — which `brew install` can't assume — and would fail late, at first
generation, with a bare "Failed to load the default metallib". Shipping the Xcode-built artifact
is the honest option.

Formula/creature.rb is generated from the canonical copy in the
[creature repo](https://github.com/Souls-in-Development/creature/blob/main/packaging/homebrew/creature.rb).
Edit it there, not here.

## Licence

The formulae here are MIT. `creature` itself is AGPLv3.
