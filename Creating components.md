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
