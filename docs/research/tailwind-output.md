# Which theme styles does Tailwind actually omit from a production build?

A mounted button can change color when its existing background rule reads a new token value. A token alone cannot create a missing hover selector or change a literal ring width. The application needs matching rules and their token values when the theme applies. An editor can load additional CSS later, but any saved effect that relies on it still needs those rules when the editor is absent.

## What shipped

I compiled a subset of the [earlier button’s classes](https://github.com/Jbmanllr/themerCN/blob/08a9813750c784990d1adcff1935a7bed3f75c8a/packages/ui/src/components/button.tsx#L6-L23) with its [pinned compiler versions](https://github.com/Jbmanllr/themerCN/blob/08a9813750c784990d1adcff1935a7bed3f75c8a/packages/themer/package.json#L87-L101). Each row changes only the indicated input from the fixture below.

| Build                                        | `.bg-spare` | `--color-spare` | Hand-written `.unused-frame:hover` |
| -------------------------------------------- | ----------- | --------------- | ---------------------------------- |
| Production                                   | Absent      | Absent          | Kept                               |
| Optimization disabled                        | Absent      | Absent          | Kept                               |
| Change the plain `@theme` to `@theme static` | Absent      | Kept            | Kept                               |
| Append `@source inline("bg-spare");`         | Kept        | Kept            | Kept                               |

Tailwind [detects complete utility names](https://tailwindcss.com/docs/detecting-classes-in-source-files). Forcing the utility generated a rule that uses `var(--color-spare)`. [Forcing variable emission](https://tailwindcss.com/docs/theme#generating-all-css-variables) supplied only the variable. The [ordinary component rule](https://tailwindcss.com/docs/adding-custom-styles#adding-component-classes) survived inside both `@layer` and `@scope` despite neither class appearing in the HTML. Optimization shortened the border to `2px solid`. No separate bundler or unused-CSS removal tool ran.

## What a local edit can change

These are the relevant production declarations, with [state conditions](https://tailwindcss.com/docs/hover-focus-and-other-states) summarized. The [inline theme aliases](https://tailwindcss.com/docs/theme#referencing-other-variables) put `var(--primary)` and `var(--ring)` directly in the rules.

| Utility                      | Observed output                                                                                                |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `bg-primary`                 | `background-color: var(--primary)`                                                                             |
| `hover:bg-primary/80`        | On `:hover` under `(hover: hover)`, uses `--primary`, mixed at a fixed 80% with transparent where supported.   |
| `focus-visible:ring-ring/30` | On `:focus-visible`, sets the ring color from `--ring`, mixed at a fixed 30% with transparent where supported. |
| `focus-visible:ring-3`       | The focus shadow adds a literal `3px` to the ring offset.                                                      |
| `rounded-4xl`                | `border-radius: var(--radius-4xl)`, initially `2rem`                                                           |
| `h-9`                        | `height: calc(var(--spacing) * 9)`                                                                             |
| `px-3`                       | `padding-inline: calc(var(--spacing) * 3)`                                                                     |

By [CSS inheritance and substitution](https://www.w3.org/TR/css-variables-1/#defining-variables), setting `--primary` on Save affects both its normal and hover backgrounds. Cancel is a sibling and keeps the root value. Save can also override its corner radius and focus color independently. Its [height](https://tailwindcss.com/docs/height) and [padding](https://tailwindcss.com/docs/padding) share `--spacing`. Reducing it from `0.25rem` to `0.2rem` on Save shrinks its height from `2.25rem` to `1.8rem` and its padding on each side from `0.75rem` to `0.6rem`.

A fifth compilation appended this block without changing either button.

```css
@theme inline {
  --spacing-9: var(--control-height, 2.25rem);
  --spacing-3: var(--control-inset, 0.75rem);
}
```

The two rules now read `var(--control-height, 2.25rem)` and `var(--control-inset, 0.75rem)` respectively. A local height override can leave padding alone. These are shared scale entries, so other utilities using those entries can also pick up an override in the same subtree.

## Reproduce

Use Node 26.13.1, PostCSS 8.5.32, `tailwindcss` 4.3.5 and [`@tailwindcss/postcss` 4.3.5](https://github.com/tailwindlabs/tailwindcss/blob/v4.3.5/packages/@tailwindcss-postcss/src/index.ts#L49-L72). Save these two files together. Run this command for each input. Set `optimize` to `false` for the second row.

```sh
NODE_ENV=production node -e '
  const css = require("node:fs").readFileSync("input.css", "utf8")
  const plugin = require("@tailwindcss/postcss")({ optimize: true })
  require("postcss")([plugin]).process(css, { from: "input.css" })
    .then(result => console.log(result.css))
'
```

`controls.html`

```html
<button
  class="bg-primary h-9 px-3 rounded-4xl hover:bg-primary/80 focus-visible:ring-3 focus-visible:ring-ring/30"
>
  Save
</button>
<button class="bg-primary h-9 px-3 rounded-4xl">Cancel</button>
```

`input.css`

```css
@import "tailwindcss" source(none);
@source "./controls.html";

:root {
  --primary: #123456;
  --ring: #654321;
}
@theme inline {
  --color-primary: var(--primary);
  --color-ring: var(--ring);
}
@theme {
  --color-spare: #abcdef;
}
@layer components {
  @scope (.framed) {
    .unused-frame:hover {
      border: 2px solid currentColor;
    }
  }
}
```

This checks compiler output. The local effects follow from the CSS. No browser trial verified the winning declarations in an application, visible changes, focus preservation or whether components stay mounted.
