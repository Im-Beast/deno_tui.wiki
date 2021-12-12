# Creating TuiInstance

```ts
import {
  compileStyler,
  createTui,
  TuiStyler,
} from "https://deno.land/x/tui@version/mod.ts";

const tuiStyler = compileStyler<TuiStyler>({
  foreground: "white",
  background: "black",
  focused: {
    attributes: ["bold"],
    background: "green",
  },
  active: {
    attributes: ["bold", "italic"],
    foreground: "black",
    background: "lightCyan",
  },
  frame: {
    foreground: "white",
    background: "black",
  },
});

const tui = createTui(Deno.stdin, Deno.stdout, {
  styler: tuiStyler,
});
```
