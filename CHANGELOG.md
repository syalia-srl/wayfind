# Changelog

## v0.1.2

- `aegis map` no longer crashes on a fresh install. The dependency allowed
  tree-sitter-language-pack 2.x, where the module-level functions wayfind calls
  moved onto `Pack` and tag queries stop matching; it is now bounded below 2
  until the port to that API (syalia-srl/aegis#1232).

## v0.1.1

- A grammar download that stalls no longer hangs every command. Grammars a
  run needs are fetched first, in a child process killed after 120 s; stderr
  names them, and a grammar that could not be had skips its files and is
  tried again on the next run (#5, syalia-srl/aegis#618).

## v0.1.0

- First release as its own package. The map was `aegis map` in aegis up to
  2.11; it brings its history, the receiver types, `--exclude`, and the
  `metrics`, `cycles`, `unused` and `diff` views.
