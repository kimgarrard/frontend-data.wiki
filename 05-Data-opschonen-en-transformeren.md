Mijn data schoon ik ook op en transformeer ik, zodat ik het goed kan gebruiken voor mijn visualisatie. Dit doe ik aan de hand van verschillende functies. 

## Clean data
De eerste functie haalt het nesten weg, eerst waren alle keys weer onderverdeeld en moest je overal .value achter zetten om de waarde op te halen. Door deze code hoeft dat niet meer. 

```javascript
//Code van Laurens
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

## Image met https
De tweede functie vervangt voor alle images de http met https, anders kunnen de afbeeldingen niet worden weergegeven. Dit doe ik aan de hand van `.replace`

```javascript
//Vervang 'http' door 'https'
function changeImageURL(results){
  results.map(result => {
    result.img = result.img.replace('http', 'https')
  })
  return results
}
```

## Jaartal in nieuwe key
De derde functie 'dupliceert' als het ware de jaartallen in een nieuwe key, genaamd dateRange. Nu heb ik dus twee keys met hetzelfde jaartal. 

```javascript
//Voeg een datRange toe met het exacte jaartal
function addDateRange(){
  data.map(result => {
	result.dateRange = result.date
  })
  return data
}
```

## Maak een range van het jaartal
De volgende functie verandert de dateRange, van een exact jaartal naar een range waar deze binnenvalt. Dit doe ik zodat ik hier straks op kan filteren. 

```javascript
//Vervang het jaartal door de juiste dateRange
function changeDateRange(){
  data.map(result => {
	if (result.dateRange > 1849 && result.dateRange < 1900) {
		result.dateRange = result.dateRange.replace(result.dateRange, '1850 - 1900')
	}

	if (result.dateRange > 1899 && result.dateRange < 1950) {
		result.dateRange = result.dateRange.replace(result.dateRange, '1900 - 1950')
	}

	if (result.dateRange > 1949 && result.dateRange < 2000) {
		result.dateRange = result.dateRange.replace(result.dateRange, '1950 - 2000')
	}

	if (result.dateRange > 1999) {
		result.dateRange = result.dateRange.replace(result.dateRange, '2000 en later')
	}
  })

  return data
}
```

## Data transformeren door nesten
De laatste functie nest de data. Ik had eerst namelijk in mijn form de options als dateRange gezet, maar dan krijg je alles te zien. Dus als je 20 objecten hebt, krijg je 20 opties in de dropdown. Dit was niet wat ik wilde, dus ben ik het gaan nesten per dateRange. Vervolgens maak ik ook nog een key met amount aan, waarbinnen staat hoeveel objecten er binnen deze dateRange vallen. 

Naast nesten per dateRange, voeg ik ook nog een nieuwe key toe dat heet 'Alle jaren'. Hierbinnen zeg ik dat alle objecten hieronder vallen. Ook gebruik ik `.sortKeys(d3.ascending)`, waardoor de jaren oplopen van laag naar hoog. 

```javascript
//Code grotendeels van Laurens, https://beta.vizhub.com/Razpudding/2e039bf6e39a421180741285a8f735a3?edit=files&file=index.js
//Nest the data per dateRange
function transformData(source){
  let transformed = d3.nest()
  	.key(function(d) { return d.dateRange; }).sortKeys(d3.ascending)
		.entries(source);
	transformed.push({ key: "Alle jaren", values: source, })
  transformed.forEach(yearRange => {
        yearRange.amount = yearRange.values.length
  })
  return transformed
}
```

## Uiteindelijke data
Mijn data ziet er nu in mijn console.log als volgt uit:

<img width="499" alt="DataConsole" src="https://user-images.githubusercontent.com/43337685/69813223-0a40d400-11f2-11ea-905d-bccffe9171eb.png">
