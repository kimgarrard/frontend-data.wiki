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

Hierna wilde ik dit toepassen op mijn website, ik wilde ervoor zorgen dat je in de console alleen objecten zag met een jaartal lager dan 1950. Dit was uiteindelijk gelukt:

```javascript
function filterByYear(results) {
  results.map(result => {
     if (result.date < 1950) {
	console.log('test: ', result);
     }
  })
}
```

Hierna wilde ik alleen dat de resultaten ook gefilterd werden, dus dat alleen deze resultaten op de kaart kwamen te staan. Hier ben ik een tijdje mee bezig geweest, tot ik bedacht dat dit eigenlijk hetzelfde werkt als de data opschonen. Ik wilde dat dit filteren eerst zou gebeuren, voordat de foto's worden geplot. Hierom heb ik dit in een losse functie gezet en deze aangeroepen in mijn main(). 
Ik kwam er alleen niet uit hoe ik de gefilterde data moest meegeven, dit lukte steeds niet met return. Uiteindelijk had Coen mij geholpen en hij zei dat ik waarschijnlijk beter .filter kan gebruiken. 

```javascript
function filterByYear(results) {
//Hulp van Coen
let newArray = results.filter(result => {
   return result.date < 1950
})

console.log('newArray: ', newArray)

return newArray
}
```

De volgende stap was om een dropdown te maken, hiervoor heb ik het [voorbeeld](https://beta.vizhub.com/Razpudding/4a61de4a4034423a98ae79d0135781f7?edit=files&file=index.js) van Laurens gebruikt. Dit was wel even puzzelen, omdat ik eerst moest uitzoeken hoe ik de data mee zou geven. Deze heb ik los opgeschreven. 

```javascript
const inputLabels = [
  {
    year: '1850 - 1900'
  },
  {
    year: '1900 - 1950'
  },
  {
    year: '1950 - 2000'
  }
];

function setupInput(data, d){
  const form = d3.select('form')
    .append('select')
    //.on('change', selectionChanged)
    .selectAll('option')
    .data(d)
    // console.log(d)
    .enter()
    .append('option')
    .attr('value', d => d.year)
    .text(d => d.year)
    // console.log("form",form)
}
```

De volgende stap was om de selectionChanged functie te gebruiken, deze zorgt ervoor dat de data verandert als de optie in het dropdown menu wordt verandert. Hier ben ik heel lang mee bezig geweest, en uiteindelijk is het nog steeds niet gelukt. Het lukte wel om in mijn console een bericht te krijgen met wat er was aangepast in de opties, dus je zag bijvoorbeeld 'GELUKT' als de optie 1900 - 1950 was aangeklikt. 

```javascript
function selectionChanged() {
//console.log('hoi ', d)
//'this' refers to the form element!
   console.log("Changing graph to reflect this variable", this.value)
   let year = this.value;
   console.log('year', year)

   console.log('this', this)
   if (year == '1900 - 1950') {
      //console.log('GELUKT')
      let newArray = data.filter(result => {
	return result.date < 1900
	})
      }

   console.log('newArray: ', newArray)

   return newArray
}
```

Wat nu alleen het probleem is is dat ik twee verschillende data moet gebruiken, namelijk de query en de inputLabels. De inputLabels kan ik in de functies gebruiken omdat deze als .data wordt meegegeven, maar de query kan ik niet gebruiken. Ik weet namelijk niet hoe ik dit mee moet geven, wanneer ik `.on('change', selectionChanged(data))` meegeef wordt deze gelijk uitgevoerd. Dat is niet de bedoeling, want dit moet pas wanneer de opties worden veranderd. 

Uiteindelijk heeft Laurens me geholpen. Ik heb nu de `let data` bovenaan staan, zodat ik deze niet steeds hoef door te geven. Hierdoor kon ik deze gebruiken in mijn functie, alleen helaas werkte dit nog steeds niet. Wanneer ik de query als data aangaf, kon ik de andere data weer niet gebruiken. 

Hierom heb ik uiteindelijk bedacht om toch de data uit mijn query aan te passen, en hier een object met dateRange in aan te maken. 

```javascript
//Voeg een range van jaar toe aan de data
function addDateRange(data){
  data.map(result => {
     result.dateRange = 'test'
  })
return data
}
```

Nu dit gelukt is, wil ik nog ervoor zorgen dat er een range komt te staan. Dit heb ik eerst geprobeerd op deze manier: 

```javascript
//Voeg een range van jaar toe aan de data
function addDateRange(data){
  data.map(result => {
     result.dateRange = function() {
	if (result.date == '1903') {
	   console.log("BOE!")
	   newArray = data.filter(result => {
		return result.date < 1900
	   })
        }
    }
  })
  return data
}
```

Dit lukte alleen niet, omdat je volgens mij geen functie binnen een nieuw object kunt schrijven. Daarom heb ik het op een andere manier opgelost, namelijk door eerst het jaartal in dateRange te zetten en vervolgens dit jaartal weer veranderen. 

```javascript
//Voeg een dateRange toe met het exacte jaartal
function addDateRange(){
  data.map(result => {
       result.dateRange = result.date
  })
  return data
}

//Vervang het jaartal door de juiste dateRange
function changeDateRange(){
  data.map(result => {
	if (result.dateRange > 1849 && result.dateRange < 1900) {
		result.dateRange = result.dateRange.replace(result.dateRange, '1850 - 1899')
	}

	if (result.dateRange > 1899 && result.dateRange < 1950) {
		result.dateRange = result.dateRange.replace(result.dateRange, '1900 - 1949')
	}

	if (result.dateRange > 1949 && result.dateRange < 2000) {
		result.dateRange = result.dateRange.replace(result.dateRange, '1950 - 1999')
	}

	if (result.dateRange > 1999) {
		result.dateRange = result.dateRange.replace(result.dateRange, '2000 en later')
	}
  })
  return data
}
```

Toen dit gelukt was, heb ik de opties in het form veranderd naar de dateRange. Wat wel een probleem hiervan was, was dat ik alle dateRanges terugkreeg, dus ik kreeg alle opties (nu 10 door limiet) in mijn form maar wel veel met dezelfde dataRange. Hierom wilde ik met nest gaan werken, maar eerst wilde ik de filterfunctie überhaupt werkend krijgen. 

Vervolgens ben ik weer verder gegaan met de selectionChanged functie. Allereerst moest ik mijn `let newArray` buiten de if statement schrijven. Daarnaast wilde ik dat de plotImages() functie opnieuw werd aangeroepen, zodat de images opnieuw geplot zouden worden. 

```javascript
//This function will change the graph when the user selects another variable
function selectionChanged() {
  //'this' refers to the form element!
  console.log("Changing graph to reflect this variable", this.value)
	let year = this.value;
	console.log('year', year)

	let newArray;

	console.log('this', this)
	if (year == '1950 - 1999') {
		console.log("Gelukt")
		newArray = data.filter(result => {
			return result.date < 1920
		})
	}

	//newArray = data;
	newArray = plotImages()
	data = newArray;

	console.log('newArray: ', newArray)

	return newArray;

}
```

Ik dacht dat het moest zoals hierboven, maar het werkte steeds niet. Roy en Wiebe hebben meegekeken en hebben mij geholpen, ze zeiden allereerst dat ik newArray wel moest meegeven in de functie, dus: `newArray = plotImages(newArray)`. 

Hierdoor is het uiteindelijk wel gelukt om het in mijn console te krijgen. Wanneer ik dan de optie veranderde, kreeg ik in de newArray minder objecten terug. De vervolgstap was om ervoor te zorgen dat dit ook op de kaart kwam te staan. Hier heb ik veel mee gepuzzeld, maar kwam ik écht niet uit. Uiteindelijk heb ik hulp aan Laurens gevraagd. Hij had mij de tip gegeven om mijn selectie en de data in een variabele op te slaan, wanneer je dit namelijk console logt kun je zien wat er met enter en exit gebeurd. 

```javascript
let images = g
      .selectAll('imageDiv')
      .data(plottableImages)

console.log('images', images)
```

Hierdoor kwam ik erachter dat de nieuwe 4 (van newArray) wel bij enter kwamen, maar er werd niks geëxit. Ook gaf Laurens mij de tip om te schetsen, dit gaf me extra inzichten. Ik snapte nu in ieder geval dat de .exit().remove() niet werkte, alleen had ik verder geen idee waarom. 

Omdat ik wist dat ik uiteindelijk de data toch moest nesten, ben ik hiermee begonnen. Ik heb de data getransformeerd en genest op dateRange, deze code heb ik van Laurens. 

```javascript
//code van Laurens, https://beta.vizhub.com/Razpudding/2e039bf6e39a421180741285a8f735a3?edit=files&file=index.js
//Nest the data per date
function transformData(source){
  let transformed = d3.nest()
  	.key(function(d) { return d.dateRange; })
		.entries(source);
  transformed.forEach(yearRange => {
    yearRange.amount = yearRange.values.length
  })
  return transformed
}
```

Vervolgens kreeg ik allemaal errors bij het plotten van mijn images, omdat mijn data er nu anders uitzag en anders genest was. Eerst wilde ik het zo oplossen:

```javascript
images
	.attr('xlink:href', d => d.values.img)
	.attr('class', 'images')
	.attr('x', function(d) {
		return projection([d.values.long, d.values.lat])[0]
	})
		.attr('y', function(d) {
		return projection([d.values.long, d.values.lat])[1]
	})
	.on("mouseover", d => showDetails(d))
	.on("mouseout", hideDetails)
```

De data zat nu genest binnen de values, maar dit werkte niet. Vervolgens heeft Robert me geholpen, hij zei dat ik nu de geneste data gebruik, terwijl ik eigenlijk de niet-geneste data moest gebruiken. Deze heb ik in een andere variabele meegegeven, waardoor het nu wel weer gewoon werkte. 

Daarna ben ik weer verder gegaan met mijn enter update exit pattern. Ik kwam er gewoon echt niet uit, het enige wat ik wel wist was dat mijn `.exit().remove()` niet werkte. Robert heeft me geholpen en uiteindelijk bleek gewoon dat ik het verkeerde verwijderde. Mijn remove stond op de images:

```javascript
let images = g
      .selectAll('imageDiv')
      .data(plottableImages)

console.log('images', images)
```

Alleen de imageDiv (bij .selectAll) bestaat helemaal niet, daarom werd er niks verwijderd. Nu ziet mijn exit code er als volgt uit:

```javascript
//exit
   g.selectAll('image').remove();
```

Nu dit gelukt is, hoef ik alleen nog maar mijn selectionChanged() functie aan te passen zodat alles werkt:

```javascript
//This function will change the graph when the user selects another variable
function selectionChanged() {
  //'this' refers to the form element!
  console.log("Changing graph to reflect this variable", this.value)
	let year = this.value;
	console.log('year', year)

	console.log('dataSelection', data)

	let newArray;

	console.log('this', this)
	if (year == '1850 - 1899') {
		newArray = data.filter(result => {
			return result.dateRange == '1850 - 1899'
		})
	}

	if (year == '1900 - 1949') {
		newArray = data.filter(result => {
			return result.dateRange == '1900 - 1949'
		})
	}

	if (year == '1950 - 1999') {
		newArray = data.filter(result => {
			return result.dateRange == '1950 - 1999'
		})
	}

	if (year == '2000 en later') {
		newArray = data.filter(result => {
			return result.dateRange == '2000 en later'
		})
	}

	plotImages(newArray)

	console.log('newArray: ', newArray)

	return newArray;

}
```

Ik twijfelde of mijn enter, update, exit pattern eigenlijk wel goed was. Nu verwijder ik namelijk alles eerst en worden er daarna weer nieuwe elementen aangemaakt. Dit heb ik even aan Laurens gevraagd, eigenlijk was de oplossing heel simpel, mijn let images zag er als volgt uit: 

```javascript
let images = g
      .selectAll('imageDiv')
      .data(plottableImages)
```

Alleen deze `imageDiv` bestond helemaal niet, ik moest dit alleen veranderen naar `.selectAll('.images')` en dan werkte het. 

## Stap 4: bij default optie 'alle jaren'
Wat mijn volgende probleem was, was dat standaard de eerste optie werd laten zien in de dropdown. Hierdoor staat er 1850 - 1900 aan het begin, terwijl op de kaart juist de foto's uit alle jaren te zien zijn. Hier ben ik heel lang mee bezig geweest en heb geprobeerd om dit op te lossen. 

Mijn eerste idee was op een extra optie toe te voegen, maar dit lukte niet. 
```javascript
const form = d3.select('form')
    .attr('value', d => d.key)
    .text('Alle jaren', d => d.key)
``` 

Ook heb ik geprobeerd om de komma door een '+' te vervangen, maar dan kreeg ik 'Alle jaren1900 - 1950'. Hier heb ik even mee gespeeld, maar ik kwam er echt niet uit. Wel had ik bedacht dat het kwam doordat de values de d => d.key zijn en dit zijn er 4. Er komen dus hoe dan ook 4 waardes uit. 

Daarna heb ik geprobeerd om in mijn html bestand de optie toe te voegen
```html
<form>
  <select class="select-css">
    <option selected> Alle jaren</option>
  </select>
</form>
```

Dit lukte wel, alleen wanneer ik vervolgens mijn javascript ging aanpassen werkte het weer niet. Dan kwam er bijvoorbeeld vier keer 'Alle jaren' te staan, of stonden wel de jaartallen in maar werd de eerste optie (1850 - 1900) overschreven door 'Alle jaren'. Hier heb ik lang mee gepuzzeld maar ben er uiteindelijk niet uitgekomen. 

Ook dit heb ik aan Laurens gevraagd. Uiteindelijk hebben we in de `transformData()` functie een nieuwe key gepusht met 'Alle jaren'. 

```javascript
//Nest the data per dateRange
function transformData(source){
  let transformed = d3.nest()
  	.key(function(d) { return d.dateRange; })
	.entries(source);
  transformed.push({ key: "Alle jaren", values: source, })
  transformed.forEach(yearRange => {
    yearRange.amount = yearRange.values.length
  })
  return transformed
}
```

Deze data werd gelijk in de opties toegevoegd, alleen moest ik er nog voor zorgen dat alle foto's ook kwamen wanneer deze optie werd aangeklikt. Eerst ging ik heel moeilijk denken, de data moest namelijk wel de gefilterde data zijn die op key gesorteerd was (dacht ik). Zo kwam ik er niet uit:

```javascript
if (year == 'Alle jaren') {
	pNumber.text('Aantal fotos: ' + filteredData[4].amount)
	newArray = filteredData.filter(result => {
		let test = result.key == 'Alle jaren'
		console.log('result', test)
		return result.key == 'Alle jaren'
	})
}
```

Uiteindelijk had ik bedacht dat ik ook gewoon alle results kon returnen, dus op dezelfde manier als bij de andere if statements. 

```javascript
if (year == '2000 en later') {
	pNumber.text('Aantal fotos: ' + filteredData[3].amount)
	newArray = data.filter(result => {
		return result.dateRange == '2000 en later'
	})
}

if (year == 'Alle jaren') {
	pNumber.text('Aantal fotos: ' + filteredData[4].amount)
		newArray = data.filter(result => {
			return result
	})
}
```

Vervolgens had ik nog het probleem dat er bij default de eerste optie komt te staan, en dit was nu '1850 - 1900' in plaats van 'Alle jaren'. Ik heb veel gezocht op het internet over hoe ik dit kan fixen in javascript, dat je de optie bij default selected maakt. Bijvoorbeeld met zulke voorbeelden:

```javascript
document.getElementById("mySelect").selectedIndex = "2";
```
```javascript
document.getElementById("orange").selected = true;
```

Dit lukte alleen steeds niet, dus uiteindelijk heb ik toch maar bedacht om een deel van mijn form in html te zetten:

```html
<form>
      <select class="select-css">
        <option></option>
        <option></option>
        <option></option>
        <option></option>
        <option selected></option>
      </select>
</form>
```
