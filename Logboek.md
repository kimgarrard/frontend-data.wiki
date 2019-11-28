Dit is een logboek waarin ik per dag heb opgeschreven wat ik heb gedaan en geleerd.

# Week 1

## Ma 18-11
Vandaag zijn we een nieuw vak begonnen, genaamd ‘frontend-data’. Ik ben begonnen met het schetsen van mijn concept. Mijn eerste idee gaat verder op mijn vorige visualisatie, namelijk dat je een wereldkaart met foto's hebt waar je op kunt klikken. Wanneer je op een foto klikt, zie je de foto in het groot met de titel, de plaatsnaam en een omschrijving. Als dit gelukt was wilde ik ook nog dat je door de tijd heen kunt klikken, waardoor je de foto's op de kaart ziet veranderen. 

![ConceptSchets](https://user-images.githubusercontent.com/43337685/69148627-fd76fe80-0ad4-11ea-9968-8eca93ac0f03.jpg)

Later ben ik alleen verder gaan nadenken en kijken in de collectie, toen zag ik dat er ook thema's zijn. Binnen die thema's zag ik veel over Papua terugkomen, en dit land vind ik heel interessant. Ik had hier namelijk al eerder dingen over gelezen. Helaas kwam ik er wel al snel achter dat je niks met die thema's met SPARQL kan. Wel ben ik verder gaan exploreren. Zo zag ik dat Marissa naar de fotograaf keek die de foto's buiten bij het Volkenkunde Museum had gemaakt, Jimmy Nelson. Deze site en foto's zijn zó mooi, ook heeft hij foto's van volken uit Papua Nieuw-Guinea. Daarna ben ik weer in de collectie gaan kijken, en zag hier al heel veel prachtige foto's tussen staan. Ik heb mijn site gebruikt van de eerste opdracht, hier heb ik een nieuwe query ingeladen met foto's uit Papua zodat ik deze allemaal kon bekijken. 

<img width="1680" alt="PapuaSite" src="https://user-images.githubusercontent.com/43337685/69148251-29de4b00-0ad4-11ea-866d-cbc28cde3d78.png">

Een concreet concept heb ik nog niet, maar het lijkt me ook heel leuk om iets met Nieuw-Guinea te doen. 

Verder heb ik vandaag een beetje verder gewerkt in mijn code, zo heb ik geprobeerd om tekst te laten verschijnen wanneer je over een foto hovert met D3. 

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

De text wordt nu aangemaakt, maar deze is nog niet helemaal zichtbaar (heeft waarschijnlijk met de positionering binnen de SVG te maken). De volgende stap is dat de tekst goed zichtbaar is en de titel van dat plaatje verschijnt. 

Verder heb ik ook geprobeerd zoom en drag toe te voegen aan mijn kaart.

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

Dit zoomen gaat nu nog niet goed, want hij zoomt niet in vanaf het midden. 
Morgen wil ik mijn repository klaarzetten en verder gaan met de zoom en tekst. 

## Di 19-11
Vandaag begonnen we met een college van Danny over interactie met D3. Deze vond ik heel fijn, ik denk dat dit ook heel erg gaat helpen voor mijn eigen code. Verder ben ik verder in de collectie gaan duiken van Papua en heb ik op de site van Jimmy Nelson gekeken. Ik zag alleen dat zijn site over de volken in Nieuw-Guinea gaat, en niet over Papua (dat hoort bij Indonesië). Toen ik de query had aangepast naar Nieuw-Guinea, kwamen er helaas maar 16 foto's uit die een lat en long hebben. 

Voor nu heb ik besloten om even verder te gaan op mijn oude idee, voor vrijdag wil ik gefixt hebben dat je op een foto kunt klikken en dat je dan de titel, de foto in het groot en een beschrijving ziet. Mocht ik dan mijn concept willen veranderen kan ik dit altijd nog toepassen op Nieuw-Guinea. 

Ik ben verder gegaan met mijn code, ik wilde ervoor zorgen dat wanneer je hovert over een plaatje dat dan de titel tevoorschijn komt. Dit heb ik eerst zo geprobeerd:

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
      .selectAll('imageDiv')
      .data(dataImg)
      .enter()
      //dankzij hulp van Laurens
      .append('image')
        .attr("xlink:href", d => d.img)
        .attr('class', 'images')
        .attr('x', function(d) {
          return projection([d.long, d.lat])[0]
        })
        .attr('y', function(d) {
          return projection([d.long, d.lat])[1]
        })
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

Verder heb ik vandaag geprobeerd om niet meer in VizHub mijn code te schrijven, maar met mijn editor. Lennart had hiervoor een tip, om een [bundler](https://parceljs.org/getting_started.html) te downloaden via parcel. Ik heb mijn code via VizHub geëxporteerd en de bundler geïnstalleerd met

```
npm install -g parcel-bundler
```

Dit gaf alleen problemen, hij kon de data namelijk niet meer vinden. Hier wil ik later mee aan de slag gaan, want ik wil uiteindelijk mijn code het liefst wel in Atom schrijven. 

## Do 21-11
Vandaag ben ik begonnen met mijn code verder schrijven. Zo heb ik er nu voor gezorgd dat wanneer je over de plaatjes hovert, je naast de titel ook het plaatje groot ziet. Mijn functies voor het hoveren zien er nu als volgt uit:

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
}

function hideDetails() {  
    detailsDiv
      .selectAll('p, img')
        .remove()
}
```

Ook heb ik gefixt dat ik nu in Atom kan werken, in plaats van in VizHub. Dit heb ik gefixt door nog een keer naar de [link](https://parceljs.org/getting_started.html) te kijken en alle stappen te volgen. Ik heb nu parcel global geïnstalleerd. 

In SPARQL heb ik mijn code iets aangepast, waardoor je ook de plaats- en landnaam kunt zien. 

<details>
<summary>SPARQL code</summary>

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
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
# een foto per lat long (met type, img, lat en long van de plaats
SELECT  (SAMPLE(?cho) AS ?cho)
        (SAMPLE(?title) AS ?title)
        (SAMPLE(?typeLabel) AS ?type)
        (SAMPLE(?img) AS ?img)
	(SAMPLE(?placeName) AS ?placeName)
        (SAMPLE(?landLabel) AS ?landLabel)
        ?lat
        ?long

WHERE {
 # vind alleen foto's
 <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
 ?type skos:prefLabel ?typeLabel .
 ?cho edm:object ?type .
  
 ?cho edm:isShownBy ?img .
 ?cho dc:title ?title .
  
 # vind bij de plaats van de foto de lat/long
 ?cho dct:spatial ?place .
 ?place skos:exactMatch/wgs84:lat ?lat .
 ?place skos:exactMatch/wgs84:long ?long .
  
 # vind bij de plaats van de het land
 ?place skos:exactMatch/gn:parentCountry ?land .
 ?place skos:prefLabel ?placeName .
 ?land gn:name ?landLabel .
  
 FILTER langMatches(lang(?title), "ned")
  
} GROUP BY ?lat ?long
```

</details>

Dit heb ik vervolgens in mijn code weer aangepast en ervoor gezorgd dat de plaats waar het vandaan komt (plaatsnaam en land) ook in het detailsvak komt. 

```javascript
detailsDiv
  	.append("p")
        .attr('class', 'DetailsTekst')
        .text('Plaats: ' + d.placeName + ", " + d.landLabel);
```

## Vr 22-11
Vandaag ben ik begonnen met css op mijn pagina toe te voegen. Daarna ben ik weer verder gegaan met het zoomen, maar dit lukte eerst nog niet goed. Ik heb meerdere sites bezocht en dingen geprobeerd, maar het lukte steeds niet. Uiteindelijk heb ik op de [wiki van Marissa](https://github.com/marissaverdonck/frontend-data/wiki/Interactie-uitwerking) gekeken, want haar was het wel gelukt. Hier had zij de link naar de [YouTube tutorial](https://www.youtube.com/watch?v=9ZB1EgaJnBU) van Curran geplaatst, deze heb ik bekeken en uiteindelijk ben ik eruit gekomen. 

```javascript
const g = svg.append('g');

svg.call(zoom().on('zoom', () => {
  g.attr('transform', event.transform);
}))
```

## Zo 24-11
Vandaag wilde ik even kijken of het me zou lukken om statisch foto's op de kaart weer te geven uit een bepaald jaar. Mijn endpoint werkte alleen even niet, waardoor ik een test in codepen heb gedaan. Dit is uiteindelijk gelukt:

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

# Week 2

## Ma 25-11
Vandaag ben ik verder gegaan met het filteren op jaartallen. Als eerste wilde ik ervoor zorgen dat het me lukte om in de console alleen de objecten te krijgen met een jaartal lager dan 1950. Dit was uiteindelijk gelukt:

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

## Di 26 - 11
Vandaag ben ik verder gegaan met het filteren en uiteindelijk heeft Laurens me geholpen. Ik heb nu de `let data` bovenaan staan, zodat ik deze niet steeds hoef door te geven. Hierdoor kon ik deze gebruiken in mijn functie, alleen helaas werkte dit nog steeds niet. Wanneer ik de query als data aangaf, kon ik de andere data weer niet gebruiken. 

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

## Wo 27-11
Vandaag ben ik begonnen met het nesten van mijn data. Ik heb de data getransformeerd en genest op dateRange, deze code heb ik van Laurens. 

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

Vervolgens kreeg ik allemaal errors bij het plotten van mijn images, omdat mijn data nu anders genest was. Eerst wilde ik het zo oplossen:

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

Daarna ben ik weer verder gegaan met mijn enter update exit pattern. Ik kwam er gewoon echt niet uit, het enige wat ik wel wist was dat mijn `.exit().remove()` niet werkte. Robert heeft me geholpen en uiteindelijk bleek gewoon dat ik het verkeerd removede. Mijn remove stond op de images:

```javascript
let images = g
      .selectAll('imageDiv')
      .data(plottableImages)

console.log('images', images)
```

Alleen de imageDiv bestaat helemaal niet, daarom werd er niks verwijderd. Nu ziet mijn exit code er als volgt uit:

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

## Do 28-11
Vandaag heb ik eerst nog even gekeken of ik dat werkend kreeg met de optie 'Alle jaren'. Uiteindelijk heb ik het aan Laurens gevraagd en hij heeft mij heel erg geholpen. Ik had eigenlijk nog twee belangrijke punten:
* Ik vroeg me af of mijn enter update exit pattern nu eigenlijk wel goed was, omdat in de functie eigenlijk eerst alles verwijderd wordt en dan alles weer opnieuw geënterd. 
* Ik wilde mijn form fixen, zodat er bij default 'alle jaren' komt te staan. 

Eerst gingen we kijken naar mijn enter update exit pattern. Ik deed het nu niet op de goede manier, omdat ik eerst alles verwijderde. Eigenlijk was de oplossing heel simpel, mijn let images zag er als volgt uit: 

```javascript
let images = g
      .selectAll('imageDiv')
      .data(plottableImages)
```

Alleen deze `imageDiv` bestond helemaal niet, ik moest dit alleen veranderen naar `.selectAll('.images')` en dan werkte het. 

Mijn volgende vraag ging dus over het form. Uiteindelijk hebben we in de `transformData()` functie een nieuwe key gepusht met 'Alle jaren'. 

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

Nu alles 'klaar' was, heb ik nog een keer naar mijn issues gekeken (dit waren er bijna 20). Zo had ik ook voor mezelf opgeschreven dat het nice was als de opties van jaartallen op volgorde van oud -> nieuw was. Dit bleek eigenlijk vrij simpel te zijn:
`.key(function(d) { return d.dateRange; }).sortKeys(d3.ascending)`

Verder heb ik:
* Via netlify mijn website gedeployd
* Readme geschreven
* Wiki bijgewerkt
* In de wiki over enter, update en exit geschreven
* Css gedaan 

