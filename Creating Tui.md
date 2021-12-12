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

# Creating TuiComponent

Deno Tui comes with several built in components. You can find them
[here](https://github.com/Im-Beast/deno_tui/tree/main/src/components).

```ts
import {
    ...,
    createButton,
} from "https://deno.land/x/tui@version/mod.ts";

const componentStyler: TuiStyler = {
  ...tuiStyler,
  background: keyword("bgBlue"),
};

createButton(tui, {
  rectangle: {
    column: 1,
    row: 1,
    width: 5,
    height: 5
  },
  label: "click",
  styler: componentStyler,
});
```

# Creating TuiComponent

Deno Tui comes with several built in components. You can find them
[here](https://github.com/Im-Beast/deno_tui/tree/main/src/components).

```ts
import {
    ...,
    createButton,
} from "https://deno.land/x/tui@version/mod.ts";

const componentStyler: TuiStyler = {
  ...tuiStyler,
  background: keyword("bgBlue"),
};

createButton(tui, {
  rectangle: {
    column: 1,
    row: 1,
    width: 5,
    height: 5
  },
  label: "click",
  styler: componentStyler,
});
```
