# A tiny language that draws SVG

I wrote this in 2020 to learn how a compiler works. A program is a list of drawing commands, and the result is an SVG file.

<img src="codeExample/envelope.svg" width="320" alt="Two curves made only of straight lines">

*[`codeExample/envelope.td`](codeExample/envelope.td): 43 lines of code, and not a single curve.*

## The language

```
Paper 100
Line 0 0 50 50
Line 0 60 60 0
```

| Command | What it does |
| --- | --- |
| `Paper <shade>` | fills the background: 0 is white, 100 is black |
| `Line <x1> <y1> <x2> <y2>` | draws a white line |

The picture is 100 by 100 units, and every number goes from 0 to 100.

## Run it

The compiled JavaScript is in the repository, so Node.js is enough:

```sh
node lib/index.js codeExample/code.td
```

The result is written to `test.svg` in the current folder.

## How it works

Four small steps, one file each:

1. [`lexer.ts`](src/lexer.ts) splits the text into words and numbers
2. [`parser.ts`](src/parser.ts) builds a syntax tree and checks the arguments
3. [`transformer.ts`](src/transformer.ts) turns that tree into a tree of SVG elements
4. [`generator.ts`](src/generator.ts) prints it as SVG

To change the compiler, run `yarn` and `yarn start`: TypeScript then rebuilds `lib` as you edit.

## License

MIT
