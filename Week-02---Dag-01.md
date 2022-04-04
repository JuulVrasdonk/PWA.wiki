# Aan de bak 🚚 
Na de eerste week te hebben gemist, moest ik even doorwerken 
om de opdrachten en stof per dag, weer bij te kunnen benen. 

Gelukkig kon ik hierbij de hulp vragen van mijn medestudenten. 
Binnen no-time had ik de volgende code in mijn ```server.js```-bestand staan: 

```js

require('dotenv').config()
 const express = require('express')
 const fetch = (...args) => import('node-fetch').then(({ default: fetch }) => fetch(...args))

 const app = express()
 const port = process.env.PORT

 // Stel ejs in als template engine
 app.set('view engine', 'ejs')
 app.set('views', './views')

 // Stel een static map in
 app.use(express.static('public'))


 // Maak een route voor de index
 app.get('/', function (req, res) {
   res.render('index', {
     pageTitle: 'Search the museum'
   })

 })

app.set('port', port || 8000)

 const server = app.listen(app.get('port'), function () {
   console.log(`Application started on port: ${app.get('port')}`)
 })

``` 

Hierbij haalde ik mijn PORT uit .env bestand. Verder vond ik deze code nog goed te begrijpen. Hier deed ik
ook nog weinig ingewikkelde dingen denk ik. 

Maar nu wilde ik ervoor zorgen dat ik de data uit de Rijksmuseum-API 
kon halen in mijn ```server.js```. Dit was al wat meer een uitdaging. 
Dit lukte me uiteindelijk op deze manier: 

```js

app.get('/search', function (req, res) {
   const key = `${apiURL}&q=${req.query.q}`

   console.log(key);
   fetch(key)
     .then(async response => {
       const data = await response.json()
       const artworks = data.artObjects
       if (artworks.length > 0) {
         res.render('search', {
           pageTitle: req.query.q,
           artworks,
           searchValue: req.query.q
         })
       } else {
         res.render('error', {
           pageTitle: 'Niks gevonden...',
           searchValue: req.query.q
         })
       }
     })
 })

```

Deze code was achteraf ook goed te begrijpen. Maar ik merkte dat ik nog 
erg op een client-side manier nadacht. In mijn client-side versie van mijn
maakte ik namelijk geen aparte route aan voor het tonen van de zoekresultaten.
Dit moest ik nu wel echt doen. 

Daarnaast moest ik ook even weten dat ik de van de ```value``` van het input-veld 
kon ophalen met ```ree.query.q```. Hier kwam de hulp van mijn medestudenten
heel goed van pas😄.