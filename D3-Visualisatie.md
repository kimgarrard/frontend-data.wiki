De afgelopen weken hebben we gewerkt met D3 en heb ik hier steeds beter mee leren werken. Voor het vak functional programming heb ik een wereldkaart gemaakt, waar ik de afgelopen twee weken verder mee ben gegaan. 

# Basis voorbeeld
Helemaal aan het begin heb ik als basis het voorbeeld van [Laurens](https://beta.vizhub.com/Razpudding/6b3c5d10edba4c86babf4b6bc204c5f0) gebruikt, om datapunten te plotten op een wereldkaart. 

<img width="1601" alt="LaurensVoorbeeld" src="https://user-images.githubusercontent.com/43337685/69820394-4e87a080-1201-11ea-82fe-69f2c851a377.png">

# Eind functional programming
Mijn site zag er toen als volgt uit: 
<img width="1065" alt="OudSite" src="https://user-images.githubusercontent.com/43337685/69820155-cbfee100-1200-11ea-9a6d-e58c37693e30.png">

Er werden plaatjes geplot op de juiste locatie, maar verder was er nog geen interactie. De afgelopen twee weken heb ik interactie toegevoegd door:
* Hover over de images, je ziet dan details
* Dropdown met tijden, je kunt door de tijd heen klikken

De basiscode waar ik verder mee ben gegaan:
```javascript
import { select, json, geoPath, geoNaturalEarth1 } from 'd3';
import { feature } from 'topojson';

const query = `PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
# een foto per land (met type, img, lat en long van de plaats
SELECT  (SAMPLE(?cho) AS ?cho)
	(SAMPLE(?title) AS ?title)
        (SAMPLE(?typeLabel) AS ?type)
        (SAMPLE(?img) AS ?img)
        (SAMPLE(?lat) AS ?lat)
        (SAMPLE(?long) AS ?long)
        ?landLabel
WHERE {
  # vind alleen foto's
  <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .
  ?cho edm:object ?type .
  # ?cho dc:title ?title .
  ?cho edm:isShownBy ?img .
  ?cho dc:title ?title .
  # vind bij de objecten het land
  ?cho dct:spatial ?place .
  ?place skos:exactMatch/gn:parentCountry ?land .
  # ?place skos:prefLabel ?placeName .
  ?land gn:name ?landLabel .
  # vind bij de plaats van de foto de lat/long
  ?place skos:exactMatch/wgs84:lat ?lat .
  ?place skos:exactMatch/wgs84:long ?long .
} GROUP BY ?landLabel
ORDER BY ?landLabel
LIMIT 10`

const endpoint = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-06/sparql"

const svg = select('svg')
const projection = geoNaturalEarth1()
const pathGenerator = geoPath().projection(projection)
```

Bovenaan importeer ik delen van D3, verder staat mijn query hierin en wat basis elementen. Hierna komen alle functies. Hieronder roep ik de functies aan, de setupMap() en drawMap() zijn de functies die de kaart maken. De data() functie is eigenlijk de main functie waarin alle andere functies worden aangeroepen. 

```javascript
//functies setupMap() en drawMap() van Laurens
//https://beta.vizhub.com/Razpudding/6b3c5d10edba4c86babf4b6bc204c5f0
setupMap()
drawMap()
data()
```

Hieronder zie je de data() functie:
```javascript
//Alle data functies aanroepen
//Code opzet van Laurens
//Function changeImageURL() en plotImages() zelf toegevoegd
//https://beta.vizhub.com/Razpudding/2e039bf6e39a421180741285a8f735a3
async function data() {
  let data = await loadJSONData(endpoint, query)
  //pas werken met data wanneer data is omgezet in json
  data = data.map(cleanData)
  data = changeImageURL(data)
  //code van Laurens, aangepast naar type
  // data = transformData(data)
  console.log(data)
  data = plotImages(data)
}
```

De eerste functie is de loadJSONData() functie, hierin wordt de query omgezet in json. 

```javascript
//Code van Laurens
//Data wordt geladen en omgezet in json
function loadJSONData(url, query){
  return json(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
    .then(data => data.results.bindings)
}
```

De volgende functie is de cleanData() functie, deze zorgt ervoor dat het minder genest zit. Eerst moest je overal .value achter zetten, maar dat hoeft nu niet meer. 

```javascript
//Code van Laurens, parameter (data) aangepast
//This function gets the nested value out of the object in each property in our data
function cleanData(data){
   let result = {}
    Object.entries(data)
    	.map(([key, propValue]) => {
	     result[key] = propValue.value
  	})
   return result
}
```

De volgende functie is de changeImageURL() functie, deze vervangt alle 'http' door https' aan het begin. Als dit niet gebeurd, kunnen de afbeeldingen niet worden weergegeven. 

```javascript
//Vervang 'http' door 'https'
function changeImageURL(results){
  results.map(result => {
    result.img = result.img.replace('http', 'https')
  })
  return results
}
```

<details>
 <summary>Code kaart maken</summary>

Om de kaart te maken maak ik gebruik van 2 functies, deze heb ik uit het voorbeeld van Laurens gebruikt. 

```javascript
function setupMap(){
  svg
    .append('path')
      .attr('class', 'sphere')
      .attr('d', pathGenerator({ type: 'Sphere' }))
}

function drawMap() {
  json('https://unpkg.com/world-atlas@1.1.4/world/110m.json').then(data => {
    const countries = feature(data, data.objects.countries);
    svg
      .selectAll('path')
      .data(countries.features)
      .enter()
      .append('path')
        .attr('class', 'country')
        .attr('d', pathGenerator)
  })
}
```

</details>

De laatste functie is de plotImages() functie, deze plot alle afbeeldingen op de juiste plek op de kaart. 

```javascript
function plotImages(data) {
    svg
      .selectAll('imageDiv')
      .data(data)
      .enter()
      .append('image')
	//met d => d.img heeft Laurens mee geholpen
        .attr("xlink:href", d => d.img)
        .attr('class', 'images')
	//c voor x&y weghalen heeft Laurens mee geholpen
        .attr('x', function(d) {
          return projection([d.long, d.lat])[0]
        })
        .attr('y', function(d) {
          return projection([d.long, d.lat])[1]
        })
}
```

# Visualisatie frontend-data

## Stap 1: details wanneer je over de image hovert
Ik ben begonnen met het proberen om tekst te laten verschijnen wanneer je over een foto hovert met D3. Daarvoor heb ik [dit voorbeeld](http://bl.ocks.org/WilliamQLiu/76ae20060e19bf42d774) gebruikt, vooral om te kijken hoe je de functies aanroept met mouseover. 

Dit is nu mijn code 
```javascript
svg
  .on("mouseover", handleMouseOver)
  // .on("mouseout", handleMouseOut);
}

function handleMouseOver(data) {  
  svg
    .append("text")
    .text('test')
    .attr('class', 'tekst')
```

De text wordt nu aangemaakt, maar deze is nog niet helemaal zichtbaar (heeft waarschijnlijk met de positionering binnen de SVG te maken). De volgende stap is dat de tekst goed zichtbaar is en de titel van dat plaatje verschijnt. Dit heb ik eerst zo geprobeerd:

```javascript
svg
  .on("mouseover", handleMouseOver)
  // .on("mouseout", handleMouseOut);
}

function handleMouseOver(data) {  
  svg
    .append("text")
    .text(function(d) {
      return [d.title];  
    });
```

Dit lukte alleen niet, dus ben ik beter naar mijn code gaan kijken. Uiteindelijk kwam ik door veel console loggen erachter dat de data niet wordt meegegeven (logisch). Lennart heeft mij geholpen en uiteindelijk is het gelukt:

```javascript
function plotImages(dataImg) {
    svg
  	.on("mouseover", d => showDetails(d))
        .on("mouseout", hideDetails);
  	
return dataImg
}

function showDetails(dataDetails) {
    detailsDiv
      .append("p")
        //.text('test')
        .attr('class', 'tekst')
        .text(dataDetails.title);
                
        console.log('test:', dataDetails.title)
}

function hideDetails() {  
    detailsDiv
      .selectAll('p')
        .remove()
}
```

Naast de titel wilde ik ook dat je het plaatje groot ziet en de plaatsnaam en het land. Mijn functies voor het hoveren zien er nu als volgt uit:

```javascript
function showDetails(d) {
    detailsDiv
      .append("p")
        .attr('class', 'DetailsTekst')
        .text(d.title);
                
        console.log('test:', d.title)
  
    detailsDiv
      .append("img")
  	.attr('src', d.img)
  	.attr('class', 'DetailsImg')
        .text('Plaats: ' + d.placeName + ", " + d.landLabel);
}

function hideDetails() {  
    detailsDiv
      .selectAll('p, img')
        .remove()
}
```

## Stap 2: zoom toevoegen aan de kaart
Daarnaast wilde ik ook zorgen dat je op de kaart kunt in- en uitzoomen, dit heb ik eerst zo geprobeerd:

```javascript
function zoomToMap(){
  svg
    .call(d3.zoom()
      	.extent([[0, 0], [width, height]])
      	.scaleExtent([1, 2])
      	.on("zoom", zoomed));
}

function zoomed() {
    svg.attr("transform", d3.event.transform);
  }
```

Dit zoomen gaat nu alleen nog niet goed, want hij zoomt niet in vanaf het midden. Ik ben later weer verder gegaan met het zoomen. Ik heb meerdere sites bezocht en dingen geprobeerd, maar het lukte steeds niet. Uiteindelijk heb ik op de [wiki van Marissa](https://github.com/marissaverdonck/frontend-data/wiki/Interactie-uitwerking) gekeken, want haar was het wel gelukt. Hier had zij de link naar de [YouTube tutorial](https://www.youtube.com/watch?v=9ZB1EgaJnBU) van Curran geplaatst, deze heb ik bekeken en uiteindelijk ben ik eruit gekomen. 

```javascript
const g = svg.append('g');

svg.call(zoom().on('zoom', () => {
  g.attr('transform', event.transform);
}))
```

## Stap 3: klikken door de tijd heen
Om te beginnen wilde ik even kijken of het me zou lukken om statisch foto's op de kaart weer te geven uit een bepaald jaar. Mijn endpoint werkte alleen even niet, waardoor ik een test in codepen heb gedaan. Dit is uiteindelijk gelukt:

```javascript
let products = [
  {
    name: "chair",
    inventory: 5,
    year: 1933
  },
  {
    name: "table",
    inventory: 10,
    year: 2001
  },
  {
    name: "sofa",
    inventory: 2,
    year: 1940
  }
];

function showNames() {
  products.map(product => {
    if (product.year < 1950) {
      console.log(product);
    }
  })
}

showNames();
```