# Solve Open Problems checking tools

The public client, standalone scoring packages and Lean checking rules for [Solve Open Problems](https://solveopenproblems.com). This repository is public: keep internal links, names and plans out of it.

## Layout

- `client/` is the command line client ([guide](client/README.md)).
- `scoring/` holds one folder per problem: `problem.json`, `verify.py`, `baseline.txt` and tests ([contract](scoring/README.md)). Verifiers use only the Python 3 standard library.
- `docs/` holds the [Lean checking rules](docs/checking-rules.md).

## Rules

- Files carry different licenses. Check [NOTICE](NOTICE) before moving, copying or adding a file, and keep it current.

## Checks

From the problem's folder under `scoring/`:

```sh
python3 -I -S -B -m unittest discover -s . -p test_verify.py
```

## How changes land

Maintainers commit on a branch, then run `land`. It opens the pull request and merges it into `main` when `Required CI` passes. No drafts. `land` waits briefly for our code review; if it stops on a finding, fix it or reply `/dismiss <evidence>` in its thread, then run `land` again.

This repository is public, so a branch, a pull request and its description are public as soon as they are pushed. Merging runs no release.

## Scrolling

Scrolling feels the same on all our products. Lists, reading pages and app screens keep the device's own scrolling: never speed it up, slow it down or smooth it. On a page that moves one screen at a time, one deliberate push turns one screen: 120 px on a trackpad, or one click of a mouse wheel. Leftover momentum never turns another, the next screen in the same direction waits 0.8 seconds, and going back works at once. Touch uses the browser's own scroll snapping.
