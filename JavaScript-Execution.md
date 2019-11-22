_DropCSS_ does not load external resources or execute `<script>` tags, so your HTML must be fully formed (or SSR'd). Alternatively, you can use [Puppeteer](https://github.com/GoogleChrome/puppeteer) and a local http server to get full `<script>` execution.

[Here's a 35 line script](/examples/execution.js) which does exactly that:

```js
import idio from '@idio/idio'
import puppeteer from 'puppeteer'
import rqt from 'rqt'
import dropcss from 'dropcss'

(async () => {
  const { app, url } = await idio({
    static: {
      use: true,
      root: 'example/www',
    },
  })
  try {
    const browser = await puppeteer.launch()
    const page = await browser.newPage()
    await page.goto(url)
    const html = await page.content()
    const styleHrefs = await page.$$eval('link[rel=stylesheet]', els => Array.from(els).map(s => s.href))
    await browser.close()

    await Promise.all(styleHrefs.map(async href => {
      const css = await rqt(href)
      let start = +new Date()

      let clean = dropcss({
        css,
        html,
      })

      console.log({
        stylesheet: href,
        cleanCss: clean.css,
        elapsed: +new Date() - start,
      })
    }))
  } catch (err) {
    console.log(err)
  } finally {
    await app.destroy()
  }
})()
```

```js
{ stylesheet: 'http://localhost:5000/styles.css',
  cleanCss: 'html{font-size: 10pt;}div{color: red;}',
  elapsed: 8 }
```