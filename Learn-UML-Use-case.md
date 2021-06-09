# <html>

<!-- START --><nav class='doctop'><a href='Learn-UML-Toestands-diagram' class='prev'><span>←</span> <small>Toestands-diagram</small></a><span> | </span><a href='Learn-UML-Verschil-klasse-object-diagram' class='next'><small>Verschil-klasse-object-diagram</small> <span>→</span></a></nav><!-- END -->

![use_ca12.jpg](use_ca12.jpg)

<table border="1" width="100%">
  <tr>
    <td width="170">Naam
    <td>Boodschappenlijst versturen
  
  <tr>
    <td width="170">Aannamen
    <td>Huisgenoot is ingelogt en zijn/haar weekschema wordt getoond.
  
  <tr>
    <td width="170">Beschrijving
    <td>
    
    1. Huisgenoot geeft aan een boodschappenlijst te willen versturen
    1. Het systeem controleert of alle het schema voor de getoonde week 
      hebben ingevuld. Zo niet dan treed er een uitzondering op. Het 
      systeem genereert een boodschappenlijst voor de getoonde week en 
      toont deze.
    1. Huisgenoot kan aan deze lijst items toevoegen en hoeveelheden 
      wijzigen. De huisgenoot kan nu kiezen:
      
        <li>ofwel de lijst wordt verwijderd (dit is een uitzondering)
        
      1. ofwel de lijst wordt bewaard, 
      1. ofwel de lijst wordt bewaard en verstuurd
      
      
    1. 
    
    
  
  <tr>
    <td width="170">Uitzonderingen
    <td>[Schema niet ingevuld] Het systeem meld dat ��n van de schema's niet 
    is ingevuld. De use case wordt afgebroken.[Lijst niet bewaren] Het 
    systeem meldt dat de boodschappenlijst verwijderd wordt. De use case 
    wordt afgebroken.
  
  <tr>
    <td width="170">Resultaat
    <td>Behalve als de use-case door het optreden van een uitzondering 
    afegbroken is, is er i het systeem een boodschappenlijst voor de 
    getoonde week.Deze kan al dan niet verstuurd zijn.
  

<p>![use_ca29.jpg](use_ca29.jpg)

# Notatie in het use-case diagram
![use_ca36.jpg](use_ca36.jpg)

<!-- START -->

## [<html>](Learn-UML-Use-case-voorbeeld)

 [Lees verder...](Learn-UML-Use-case-voorbeeld)

<!-- END -->

<!-- START --><nav class='doctop'><a href='Learn-UML-Toestands-diagram' class='prev'><span>←</span> <small>Toestands-diagram</small></a><span> | </span><a href='Learn-UML-Verschil-klasse-object-diagram' class='next'><small>Verschil-klasse-object-diagram</small> <span>→</span></a></nav><!-- END -->

