Perhaps you want to take one giant CSS file and purge it against multiple HTML sources, thus retaining any selectors that appear in any HTML source. This also applies when using Puppeteer to invoke different application states to ensure that DropCSS takes every state into account before cleaning the CSS. The idea is rather simple:

1. Run DropCSS against each HTML source.
1. Accumulate a whitelist from each result.
1. Run DropCSS against an empty HTML string, relying only on the accumulated whitelist.

```js
import dropcss from 'dropcss'

// super mega-huge combined stylesheet
let css = `
    em {
        color: red;
    }

    p {
        font-weight: bold;
    }

    .foo {
        font-size: 10pt;
    }
`

// html of page (or state) A
let htmlA = `
    <html>
        <head></head>
        <body>
            <em>Hello World!</em>
        </body>
    </html>
`

// html of page (or state) B
let htmlB = `
    <html>
        <head></head>
        <body>
            <p>Soft Kitties!</p>
        </body>
    </html>
`

// whitelist
let whitelist = new Set()

let resA = dropcss({
  css,
  html: htmlA,
})

// accumulate retained A selectors
resA.sels.forEach(sel => whitelist.add(sel))

let resB = dropcss({
  css,
  html: htmlB,
})

// accumulate retained B selectors
resB.sels.forEach(sel => whitelist.add(sel))

// final purge relying only on accumulated whitelist
let cleaned = dropcss({
  html: '',
  css,
  shouldDrop: sel => !whitelist.has(sel),
})

console.log(cleaned.css)
```
```css
em{color: red;}p{font-weight: bold;}
```
