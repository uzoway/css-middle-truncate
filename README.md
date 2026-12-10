# Middle truncation in CSS

Truncate long text in the middle with CSS only, so a file name keeps its ending: `Kemi-and-T…g-budget-v3.xlsx`. No JavaScript, and no splitting the string.

![A file list with long names cut in the middle, each keeping its ending](docs/preview.png)

**[Live demo and write-up](https://uzookafor.com/middle-truncate/)** · [Plain demo in this repo](index.html)

## Why

Browsers can only cut text at the end. `text-overflow: ellipsis` drops whatever comes last, and in a file name that's usually the part you need: the version, the date, the extension. `budget-v3.xlsx` and `budget-v4-after-venue-call.xlsx` can end up looking exactly the same.

The usual fix is to split the name in two, by hand or in JavaScript, and give the first half an ellipsis. This keeps the name as one piece of text instead:

- Copy, find in page and screen readers get the whole name.
- The "…" only appears when the name doesn't fit.
- Every cut falls between whole characters, so emoji and accents are never split.

## Usage

Add [`middle-truncate.css`](middle-truncate.css) (645 characters minified), then write each name like this:

```html
<span class="mt" data-name="budget-v3.xlsx">
  <span>
    <span dir="auto" data-name="budget-v3.xlsx">budget-v3.xlsx</span>
  </span>
</span>
```

The name goes in three times from the same variable: once as the text, and in `data-name` on the outer and inner spans for the CSS to draw from. Both copies are needed, because Safari 18 reads `attr()` from the element that uses it. `dir="auto"` keeps each name's own direction.

`.mt` behaves like a single line of text. In a flex or grid row, give it room to shrink (`minmax(0, 1fr)` in grid, `min-width: 0` in flex).

The end it keeps is about 12 characters wide. Change it with `--end`:

```css
.file-list .mt {
  --end: 16ch;
}
```

## Add-ons

Each covers one case the core leaves out. Add only what your list needs.

| File | What it's for | Size |
|---|---|---|
| [`add-ons/rtl.css`](add-ons/rtl.css) | Arabic and Hebrew names start on the right, so the cut mirrors: start on the right, end on the left. | +68 |
| [`add-ons/narrow.css`](add-ons/narrow.css) | When the row can't hold the whole end and a little of the start, it shows only the end, so the extension stays whole. | +166 |
| [`add-ons/wide-end.css`](add-ons/wide-end.css) | The end is 12ch wide, which holds about 12 Latin characters but only about 8 CJK ones. Put `cjk-list` on a list to use 12ic. | +25 |
| [`add-ons/tight.css`](add-ons/tight.css) | For line-heights under 1.4: gives glyphs room above and below the clip, so tall letters, accents and emoji aren't cut. | +67 |

Sizes are characters, minified.

## How it works

A hidden copy of the name is turned on its side with `writing-mode`, so its height is the name's width. The middle span is a size container, and a container query compares the two: when the box is taller than it is wide, the name is wider than the row.

Only then does the visible line change. It becomes a right-to-left paragraph that starts with another copy of the name and a "…", and `text-indent` sets where its first line breaks, so the second line reads start, "…", end. Only that line shows.

The CSS file has a comment on each part if you want the detail.

## Browser support

It needs size container queries, the `lh` unit and alternative text in `content` (the `/ ""` after `attr()`). By MDN's compatibility data, that means:

- Chrome and Edge 109 or later
- Safari 17.4 or later, on macOS and iOS
- Firefox 128 or later

Tested in current Chrome, Firefox and Safari, in Safari 18 on a Mac, and on an iPhone.

## Known limits

- One line only.
- The name has to be in the markup three times, as above.
- Without the narrow-rows add-on, a very narrow row can lose the start entirely.
- In Chrome and Safari, double-clicking at the far left of a cut name selects from the end of the visible start.

## Is there a `text-overflow: middle`?

Not yet. A middle ellipsis has been discussed by the CSS Working Group since 2019 ([csswg-drafts #3937](https://github.com/w3c/csswg-drafts/issues/3937)), and in April 2024 the group resolved to start work on one in CSS Overflow Level 4. The idea is a `middle` position for `text-overflow`, but the syntax isn't settled and no browser ships it.

## Licence

MIT. See [LICENSE](LICENSE).

Made by [Uzo Okafor](https://uzookafor.com).
