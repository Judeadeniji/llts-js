# LLTS-JS

TypeScript prototype of **LLTS** (**Low Level TypeScript**) — a learning implementation of the scanner, parser, compiler, and VM.

The forward-path Zig implementation (tests, examples, stdlib, docs) lives in [`llts-zig`](../llts-zig).

> Personal learning experiment — not production software.

## Setup

```bash
bun install
```

## Run

```bash
bun run src/index.ts -i ../llts-zig/examples/functions.lls
```

(Or copy/keep local samples; the canonical `examples/` and language suite are in `llts-zig`.)

## Example

```lls
@func add(a: i32, b: i32): i32 {
    return a + b;
}

@func main() {
    $a = 1;
    $b = 2;
    $c = add(a, b);
    print(c);
}
```
