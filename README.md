# calc

A tiny calculator in Ura: type an expression, see the tree, get the result.

```
  > 1+2*3
  ┌ calculate  1+2*3
  │ ast
  │ op: +
  │ ├─ 1
  │ └─ op: *
  │    ├─ 2
  │    └─ 3
  └ result: 7
```

## Run

```
ura install
ura main.ura
./main
```

Empty line exits.

## Layout

```
main.ura       REPL
src/lexer.ura  tokens
src/parser.ura tree + eval
```

## Depends on

`@/core` only.

## See also

- [uranest/ura](https://github.com/uranest/ura)
- [uranest.github.io/website](https://uranest.github.io/website)
- [github.com/uranest](https://github.com/uranest)
