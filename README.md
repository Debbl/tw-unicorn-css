# tw-unicorn-css

## install

```bash
pnpm install tw-unicorn-css
```

## usage

Add the following line to your `app.css` or `globals.css` file:

```css
@import 'tw-unicorn-css';
```

## utilities

### `grid-cols-fill-*`

```css
.grid-cols-fill-12 {
  grid-template-columns: repeat(
    auto-fill,
    minmax(calc(var(--spacing) * 12), 1fr)
  );
}
```

### `grid-cols-fit-*`

```css
.grid-cols-fill-12 {
  grid-template-columns: repeat(
    auto-fit,
    minmax(calc(var(--spacing) * 12), 1fr)
  );
}
```
