<div>The data project utilizes EntityFrameworkCore as an ORM to convert MS SQL database data into hard typed entity objects.</div>
<h3>POKEDEXDBContext</h3>
<div>This class inherits from DbContext, who's instance represents a session with the POKEDEXDB. This class contains all DbSets, constraints, and entities for the POKEDEXDB. It is referenced via a Repository pattern within Pokedex Repository.</div>
