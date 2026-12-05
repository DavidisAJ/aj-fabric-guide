# A&J Fabric Guide

The fabric and price guide for A&J Upholstery LLC (Las Vegas), served by GitHub Pages at
https://davidisaj.github.io/aj-fabric-guide/

- `index.html` is the whole site: one page, no build step, no server.
- Prices, units, contacts and book names are written into the HTML so they show without JavaScript. JavaScript adds the color picker, search, copy and quote links.

## Changing a price

Edit the `PRICES` list near the top of the script in `index.html`, then change the same amount in the HTML text (search the file for the old amount, for example `$68.90`). On load the script rewrites every `data-price` spot from `PRICES`, so a missed spot still shows the right number to visitors with JavaScript.

## Sample books and colors

`books` in `index.html` holds the 13 Charlotte Fabrics books. Each book lists its color codes in `colors`. `specs` and `sv` hold each color's own specifications, read from that color's page on charlottefabrics.com (date in `SPECS_CHECKED`). A `_` in a color's `sv` entry means the value was not verified, so the page leaves it out and links to Charlotte's pattern page and spec sheet instead.

## Links customers can share

- A color: `#book-durables-iv/D3182`
- A book: `#book-durables-iv`
- Sections: `#prices`, `#fabrics`, `#books`, `#quote`, `#visit`

## Quote form

Quote buttons open https://form.typeform.com/to/lQnDheKb with `source=fabric_guide`. A selected color adds `fabric_book`, `fabric_color` and `fabric_code`. Typeform keeps these only after they are added under Logic → Pull data in (URL parameters) on the form.
