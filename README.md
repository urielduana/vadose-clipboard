# Clipboard with Clear

Omarchy's clipboard history with a command that clears it.

## What it adds

- `omarchy-shell vadose.clipboard clear` empties the history

## Install

```bash
omarchy plugin add https://github.com/urielduana/vadose-clipboard.git --enable
```

## Remove

```bash
omarchy plugin remove vadose.clipboard
```

It replaces `omarchy.clipboard` while enabled. Omarchy's own version returns when this one is removed or disabled.

## Requirements

- Nothing beyond Omarchy
- Made on Omarchy 4.6

## Origin and license

Based on [Omarchy](https://github.com/omacom/omarchy)'s clipboard plugin by David Heinemeier Hansson (MIT, `LICENSE-OMARCHY`). The first commit is the original, so the history shows every change. Changes are MIT, see `LICENSE`. Not an official Omarchy plugin.
