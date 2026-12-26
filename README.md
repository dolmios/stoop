# stoop

![Stoop Kid Steps Off](./apps/website/public/stoop.jpg)

> **Retired.** Stoop is no longer maintained. The code stays here as a reference. For new work, use [Vanilla Extract](https://vanilla-extract.style).

Stoop is a type-safe CSS-in-JS library for React, modelled on [Stitches](https://stitches.dev). It has a `styled` API with variants, design tokens backed by CSS variables, multiple themes, server rendering, and no runtime dependencies beyond React.

I built it as a clean cutover from Stitches, and used it with its companion component library, Stoop UI, on my own sites.

```tsx
import { createStoop } from "stoop";

const { styled } = createStoop({
  theme: {
    colors: { primary: "#0070f3", text: "#ffffff" },
    space: { small: "8px", medium: "16px" },
  },
});

const Button = styled("button", {
  backgroundColor: "$primary",
  color: "$text",
  variants: {
    size: {
      small: { padding: "$small" },
      medium: { padding: "$medium" },
    },
  },
});

<Button size="small">Click me</Button>;
```

## What's here

| Path                                           | What it is                                                                                                                |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| [`packages/stoop`](./packages/stoop)           | The library. [ARCHITECTURE.md](./packages/stoop/ARCHITECTURE.md) covers the internals.                                    |
| [`packages/stoop-ui`](./packages/stoop-ui)     | 14 React components with light and dark themes, built on Stoop.                                                           |
| [`packages/stoop-swc`](./packages/stoop-swc)   | The first sketch of a Rust compiler. The [`swc` branch](https://github.com/dolmios/stoop/tree/swc) has the later version. |
| [`packages/benchmarks`](./packages/benchmarks) | Benchmarks and bundle analysis against Stitches.                                                                          |
| [`apps/website`](./apps/website)               | The docs site, written in MDX with Next.js.                                                                               |
| [`apps/playground`](./apps/playground)         | A Vite playground for the components.                                                                                     |

## Why it's retired

Stoop generates its CSS at runtime, as Stitches did. Build-time tools give you the same typed tokens and variants without that runtime cost, and Vanilla Extract is mature and widely used. The compiler below was closing that gap, but keeping it going would have meant maintaining a second version of a tool that already exists.

## The build-time version

The [`swc` branch](https://github.com/dolmios/stoop/tree/swc) rebuilds Stoop as a compiler: a Rust SWC plugin that turns `styled` calls into atomic CSS at build time, with integrations for Next.js and Vite. It adds default and compound variants, which the published version lacks. It was never merged or published.

To run its Rust tests, pin `swc_core` to `=57.0.1` in `packages/stoop/Cargo.toml`. The branch leaves the version open, and newer releases have breaking changes.

## Known issues in 0.6.3

- `defaultVariants` is silently ignored and writes invalid CSS.
- `Component.selector` doesn't match anything, because its class is never added to the rendered element.
- Props that share a name with a CSS property become styles. For example, `width` and `height` on `styled("img")` never reach the HTML.
- `globalCss` drops `*` selectors and mangles quoted attribute selectors such as `[aria-hidden='true']`. Stoop UI's own `*` reset, including `box-sizing: border-box`, is never applied as a result.
- Compound variants aren't supported.
- It is larger than Stitches: about 10.1 KB against 6.5 KB, minified and gzipped.

## Running it

Requires [Bun](https://bun.sh).

```sh
bun install
bun run build:all       # stoop and stoop-ui
bun run test
bun run dev             # docs site
bun run dev:playground  # component playground
bun run benchmark
```

## License

MIT © [Jackson Dolman](https://github.com/dolmios)
