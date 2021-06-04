# <html>
<!-- DOCGEN START -->
Volgend artikel [Learn UML Use case](Learn-UML-Use-case)  
Voorgaand artikel [Learn UML Toestands diagram](Learn-UML-Toestands-diagram)  
Hoofd artikel [UML](UML)  
<!-- DOCGEN END -->
<table border="1" width="100%">
	<tr>
		<td width="170">Naam</td>
		<td>Boodschappenlijst versturen</td>
	</tr>
	<tr>
		<td width="170">Aannamen</td>
		<td>Huisgenoot is ingelogt en zijn/haar weekschema wordt getoond.</td>
	</tr>
	<tr>
		<td width="170">Beschrijving</td>
		<td>
		<ol>
			<li>Huisgenoot geeft aan een boodschappenlijst te willen versturen</li>
			<li>Het systeem controleert of alle het schema voor de getoonde week 
			hebben ingevuld. Zo niet dan treed er een uitzondering op. Het 
			systeem genereert een boodschappenlijst voor de getoonde week en 
			toont deze.</li>
			<li>Huisgenoot kan aan deze lijst items toevoegen en hoeveelheden 
			wijzigen. De huisgenoot kan nu kiezen:
			<ul>
				<li>ofwel de lijst wordt verwijderd (dit is een uitzondering)
				</li>
				<li>ofwel de lijst wordt bewaard, </li>
				<li>ofwel de lijst wordt bewaard en verstuurd</li>
			</ul>
			</li>
			<li></li>
		</ol>
		</td>
	</tr>
	<tr>
		<td width="170">Uitzonderingen</td>
		<td>[Schema niet ingevuld] Het systeem meld dat één van de schema's niet 
		is ingevuld. De use case wordt afgebroken.<p>[Lijst niet bewaren] Het 
		systeem meldt dat de boodschappenlijst verwijderd wordt. De use case 
		wordt afgebroken.</td>
	</tr>
	<tr>
		<td width="170">Resultaat</td>
		<td>Behalve als de use-case door het optreden van een uitzondering 
		afegbroken is, is er i het systeem een boodschappenlijst voor de 
		getoonde week.Deze kan al dan niet verstuurd zijn.</td>
	</tr>
</table>

</body>

</html>


