# Service Workers ⛑️ 
In het college over service workers leerde ik
wat service workers zijn. Het werd mij duidelijk dat 
service workers een essentieel onderdeel zijn van een 
Progressive Web App. Mocht het vak nou net zo heten! 
Ik dook met enig enthousiasme de wereld van service workers in. 

Dit enthousiasme maakte gauw plaats voor irritatie en wanhoop...

## Goede voorbeelden
Ik probeerde via voorbeelden van [Google](https://developers.google.com/web/tools/workbox/guides/get-started) en [MDN](https://github.com/mdn/serviceworker-cookbook/blob/master/offline-status/index.js) 
mijn eigen service worker aan de praat te krijgen. Ik moest eerst mijn service-worker registreren in mijn ```script.js```
Dit deed ik zo: 


```js

if ('serviceWorker' in navigator) {
     navigator.serviceWorker.register('/service-worker.js');
}

```

Daarna kon ik in ```service-worker.js``` zelf aan de gang.  Ik mixte wat van
de hierboven genoemde voorbeelden en een voorbeeld van Joost, waar ik het zo verder
over ga hebben. 


```js

 const PRECACHE = 'precache-v1';
 const RUNTIME = 'runtime';


 const PRECACHE_URLS = [
   '/',
   '/style.css',
   '/js/script.js'
 ];

 self.addEventListener('install', event => {
   event.waitUntil(
     caches.open(PRECACHE)
       .then(cache => cache.addAll(PRECACHE_URLS))
       .then(self.skipWaiting())
   );
 });

 self.addEventListener('activate', event => {
   const currentCaches = [PRECACHE, RUNTIME];
   event.waitUntil(
     caches.keys().then(cacheNames => {
       return cacheNames.filter(cacheName => !currentCaches.includes(cacheName));
     }).then(cachesToDelete => {
       return Promise.all(cachesToDelete.map(cacheToDelete => {
         return caches.delete(cacheToDelete);
       }));
     }).then(() => self.clients.claim())
   );
 });

 self.addEventListener('fetch', event => {
   if (event.request.url.startsWith(self.location.origin)) {
     event.respondWith(
       caches.match(event.request).then(cachedResponse => {
         if (cachedResponse) {
           return cachedResponse;
         }

         return caches.open(RUNTIME).then(cache => {
           return fetch(event.request).then(response => {
             // Put a copy of the response in the runtime cache.
             return cache.put(event.request, response.clone()).then(() => {
               return response;
             });
           });
         });
       })
     );
   }
 });

```

Om heel eerlijk te zijn snap ik deze code niet tot in de details. Maar in de grote lijnen 
snap ik het heel goed. Hiermee bedoel ik het installeren van de bestanden die je offline
wilt gebruiken en het activeren en fetchen. 

## De scope 🎯 
Omdat de scope van een service-worker alleen in de map en onderliggende
mappen staat, had ik moeite met het werkend krijgen van mijn service-worker. 
Ik kwam erachter dat mijn mijn ```service-worker.js``` niet in de goede map zat. 
Ik kon maar niet uitvinden in welke map mijn service-worker moest staan. 

## De redding
Uiteindelijk kwam ik op dit voorbeeld wat gewoon in de PWA-repo staat. Hierin kon ik afkijken 
waar de ```service-worker.js``` moest komen te staan. Dit moest in de ```public``` map komen.
Zodat ik hier alle onderliggende assets kon gebruiken.


## Ruimte voor verbeteringen
Er is zeker nog ruimte voor verbeteringen. Momenteel laat mijn service worker namelijk gewoon mijn 
normale homepage als ik offline ben. Hier kan de gebruiker nog gewoon het zoekveld gebruiken. Maar de
app kan natuurlijk geen zoekresultaten terug geven omdat er geen internet verbinding is. Daarom wil ik in 
de offline versie de zoekbalk weghalen en vervangen voor een bericht waarin staat dat je offline bent.


