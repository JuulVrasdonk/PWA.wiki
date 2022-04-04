# Dynamische details 🧭 
Ik wilde op dag 02 ervoor zorgen dat ik mijn hele 
app server-side had staan zodat ik daarna verder kon
werken aan service-workers. 

## Moeite met het doorgeven van data.
Ik had veel moeite met het bedenken hoe ik de data 
over een zoekresultaat door kon geven aan detail-route. 
Door wat voorbeelden te bekijken kwam ik erachter
dat je de data opnieuw moest fetchen op de detail-pagina. 

Dit lukte mij alleen maar niet. Ik wilde namelijk het ID van
het zoekresultaat gebruiken om opnieuw de data opnieuw te fetchen. 
Maar de API leek alleen geen resultaten te kunnen vinden voor het 
ID. 

Na heel wat dingen geprobeerd te hebben kwam ik erachter dat er naast 
het ID ook een objectNumber is. Dit nummer gaf ik vervolgens op deze manier
door in mijn ```search.ejs```:

```ejs

       <% artworks.forEach(artwork => { %>
                <% if(artwork.webImage) {%>
                <li>
                    <a href="/detail/<%= artwork.objectNumber %>">
                        <figure>
                            <img src="<%= artwork.webImage.url%>" alt="<%= artwork.longTitle %>">
                            <figcaption><%= artwork.title %></figcaption>
                        </figure>
                    </a>
                </li>
                <% } else{ %>
                <% } %>
        <% }) %>

```
Vervolgens kon ik in ```server.js``` dit objectNumber zo gebruiken, 
om de details te fetchen: 


```js

app.get('/detail/:id', function (req, res) {
   const ID = req.params.id;
   const baseURL = `https://www.rijksmuseum.nl/api/nl/collection/`
   const getURL = baseURL + `${ID}?key=${apiKey}`

   fetch(getURL)
     .then(async response => {
       const data = await response.json()
       const artwork = data.artObject;

       res.render('detail', {
         pageTitle: artwork.title,
         artwork
       })
     })
 })

```

Achteraf heel logisch. Maar het heeft me toch veel tijd 
gekost. 
