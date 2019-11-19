Dit is een logboek waarin ik per dag heb opgeschreven wat ik heb gedaan en geleerd.

## Ma 18-11
Vandaag zijn we een nieuw vak begonnen, genaamd ‘frontend-data’. Ik ben begonnen met het schetsen van mijn concept. Mijn eerste idee gaat verder op mijn vorige visualisatie, namelijk dat je een wereldkaart met foto's hebt waar je op kunt klikken. Wanneer je op een foto klikt, zie je de foto in het groot met de titel, de plaatsnaam en een omschrijving. Als dit gelukt was wilde ik ook nog dat je door de tijd heen kunt klikken, waardoor je de foto's op de kaart ziet veranderen. 
Later ben ik alleen verder gaan nadenken en kijken in de collectie, toen zag ik dat er ook thema's zijn. Binnen die thema's zag ik veel over Papua terugkomen, en dit land vind ik heel interessant. Ik had hier namelijk al eerder dingen over gelezen. Helaas kwam ik er wel al snel achter dat je niks met die thema's met SPARQL kan. Wel ben ik verder gaan exploreren. Zo zag ik dat Marissa naar de fotograaf keek die de foto's buiten bij het Volkenkunde Museum had gemaakt, Jimmy Nelson. Deze site en foto's zijn zó mooi, ook heeft hij foto's van volken uit Papua Nieuw-Guinea. Daarna ben ik weer in de collectie gaan kijken, en zag hier al heel veel prachtige foto's tussen staan. Een concreet concept heb ik nog niet, maar het lijkt me ook heel leuk om iets met Nieuw-Guinea te doen. 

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