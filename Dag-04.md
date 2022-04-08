# Performance 🚗 
Ik begon dag 04 met het verbeteren van mijn service workers. Ik voegde eerst een offline-bericht toe aan mijn /offline route. 
Maar ik bleef maar de homepage zien als ik mijn internet uitzette. Uiteindelijk kwam ik erachter dat mijn servive-worker al die tijd 
gewoon werkte. Maar ik zette zelf steeds het internet uit op mijn MacBook in plaats van het simuleren in de devtools. Hierdoor liet mijn localhost nog steeds mijn homepage zien. Omdat de localhost niet perse internet nodig heeft. 

## Performance fixes
Ik heb een paar performance fixes gedaan om een 100 performance score te krijgen in Lighthouse. 
1. Minify 
```js
const minify = require('express-minify')
...

app.use(minify())
```

2. Compression
```js
const compression = require('compression')
...

app.use(compression())
```

3. Cache-control
```js
app.use(function(req, res, next) {
  if (req.method == "GET" && !(req.rawHeaders.toString().includes("text/html"))) {
      res.set("Cache-control", "public, max-age=31536000")
  }
  next()
})
```

4. font-display: swap;
```css
@font-face {
    font-family: "Rijks-Normal";
    src: url("./assets/fonts/Rijksmuseum-Normal.woff") format("woff");
    font-display: swap;
}

```

## Resultaat
Homepage: 
💯 Performance
💯 Accessibility
💯 Best Practices
💯 SEO
✅ PWA

Search: 
💯 Performance
💯 Accessibility
💯 Best Practices
💯 SEO
✅ PWA

Detail: 
💯 Performance
💯 Accessibility
💯 Best Practices
💯 SEO
✅ PWA
