# console

Interactive console output and input — the canonical way to write to and read from the terminal in Quirk. Output: `console.log(...args)` — write to stdout, args joined by space + newline `console.

This package is also bundled with the Quirk compiler at
`<QUIRK_HOME>/packages/console/`, so `use console` works out of the box on a
fresh install. This repo is the canonical home — when you want a version
newer than the one your compiler shipped with, install it explicitly:

```bash
quirk pkg install console             # latest tag from this repo
quirk pkg install console@1.0.0       # pinned
```

The compiler-shipped registry maps the bare name `console` to this repo
(since v1.4.0), so no `quirk pkg registry add` is needed.

## Origin

Split from `quirk-compiler/packages/console/` in compiler v1.5.0 as part of
the stdlib-in-independent-repos rollout. Source history before that lives
in [AlexVachon/quirk](https://github.com/AlexVachon/quirk).

## License

MIT (see [`LICENSE`](LICENSE)).
