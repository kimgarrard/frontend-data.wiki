Enter, update en exit is een patroon die je bij D3 kunt gebruiken. Dit gebruik je wanneer je bijvoorbeeld een grafiek hebt die verandert of bij een kaart waarbij je filtert. 

## Enter
Met enter identificeer je de html elementen die moeten worden toegevoegd. Er worden zoveel als nodig toegevoegd, dus stel jij hebt een Array met 10 objecten. Hiervan wil je alle titels weergeven in `<h2>` elementen, dan zorgt `.enter()` ervoor dat er uiteindelijk 10 `<h2>` elementen worden aangemaakt. Je moet dan wel `.append('h2')` gebruiken. 

## Update
Update is geen functie, maar een pattern. Met update zorg je ervoor dat je data (zoals de naam al zegt) geüpdate wordt. Met de al bestaande elementen (bijvoorbeeld h2) `.attr` je bijvoorbeeld de `.text()`. Doordat je update gebruikt, kun je interactie toevoegen omdat je met de oude data opnieuw naar de waardes kijkt. 

## Exit
Met exit verwijder je alle html elementen die leeg blijven. Stel je hebt bijvoorbeeld 