Enter, update en exit is een patroon die je bij D3 kunt gebruiken. Dit gebruik je wanneer je bijvoorbeeld een grafiek hebt die verandert of bij een kaart waarbij je filtert. 

# Enter
Met enter identificeer je de html elementen die moeten worden toegevoegd. Er worden zoveel als nodig toegevoegd, dus stel jij hebt een Array met 10 objecten. Hiervan wil je alle titels weergeven in `<h2>` elementen, dan zorgt `.enter()` ervoor dat er uiteindelijk 10 `<h2>` elementen worden aangemaakt. Je moet dan wel `.append('h2')` gebruiken. 

# Update
Update is geen functie, maar een pattern. Met update zorg je ervoor dat je data (zoals de naam al zegt) geüpdate wordt. Met de al bestaande elementen (bijvoorbeeld h2) `.attr` je bijvoorbeeld de `.text()`. Doordat je update gebruikt, kun je interactie toevoegen omdat je met de oude data opnieuw naar de waardes kijkt. 

# Exit
Met exit verwijder je alle html elementen die leeg blijven. Stel je hebt bijvoorbeeld eerst 10 h2 elementen. Dan schrijf je een code waarbij je zegt dat alleen de h2 elementen met de text 'Hallo' moeten blijven staan. Stel dit zijn er dan 4, dan blijven er 6 over die niet aan de eis voldoen. Door dan op het h2 element `.exit().remove()` te gebruiken worden deze zes verwijderd. 
De `.exit().remove()` worden bijna altijd achter elkaar gebruikt. De exit die maakt een selectie van de elementen die verwijderd moeten worden, en remove zorgt ervoor dat deze ook daadwerkelijk worden verwijderd. 

# Zelf toegepast
Dit enter, update en exit pattern heb ik zelf ook toegepast. Op mijn site zie je een wereldkaart met foto's hierop geplot, aan het begin zie je alle foto's uit alle jaartallen. Wanneer je een optie (in een soort dropdown) selecteert, bijvoorbeeld 1900 - 1950, wordt de functie `plotImages()` opnieuw aangeroepen en wordt er gebruik gemaakt van het pattern. 

Mijn functie ziet er als volgt uit, in de comments zie je wat enter, update en exit is:
```javascript
function plotImages(plottableImages) {

    let images = g
      .selectAll('.images')
      .data(plottableImages)

    //enter
    images
      .enter()
      //dankzij hulp van Laurens
      .append('image')
        .attr('xlink:href', d => d.img)
        .attr('class', 'images')
        .attr('x', function(d) {
          return projection([d.long, d.lat])[0]
        })
        .attr('y', function(d) {
          return projection([d.long, d.lat])[1]
        })
  	.on("mouseover", d => showDetails(d))
        .on("mouseout", hideDetails);

    //update
    images
      .attr('xlink:href', d => d.img)
      .attr('class', 'images')
      .attr('x', function(d) {
	return projection([d.long, d.lat])[0]
      })
      .attr('y', function(d) {
	return projection([d.long, d.lat])[1]
      })
      .on("mouseover", d => showDetails(d))
      .on("mouseout", hideDetails)

    //exit
    images.exit().remove();

}
```

* Je ziet bovenaan mijn `.enter()`. Deze enter staat op de images, de images `.selectAll(.images)` selecteert alles met de className images, maar deze bestaan nog niet. Ook wordt de data meegegeven aan de images. Vervolgens `.enter()` ik op de images, waardoor deze worden toegevoegd zodra er waardes aan worden toegekend. 

* Na de `.enter()` append ik het svg image element. Vervolgens geef ik hier allerlei waardes aan mee, zoals de link van de images, de x en y positie van de images (dit komt allemaal uit mijn sparql query). Ook geef ik ze een class mee en een functie die wordt uitgevoerd wanneer er met de muis over de images wordt bewogen. 

* Na het enter stuk zie je ook een update pattern. Deze lijkt qua structuur heel erg op het enter deel, alleen wordt er niks nieuws aangemaakt (geen nieuwe images). De update werkt hier, omdat hij opnieuw kijkt naar de images. Deze bevat nog steeds `selectAll(.images)`, maar dit keer bestaan de images dus wel met de className images. 

* Na het update pattern wordt ook nog `.exit().remove()` uitgevoerd op de images. Dit zorgt ervoor dat de images die niet bij de 'eis' horen, worden verwijderd. Wanneer ik deze regel weghaal, zou simpelweg alles blijven staan. 
