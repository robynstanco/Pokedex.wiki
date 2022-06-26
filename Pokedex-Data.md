<div>The data project utilizes EntityFrameworkCore as an ORM to convert MS SQL database tables into hard typed entity objects.</div>
<h3>POKEDEXDBContext</h3>
<div>This class inherits from DbContext, who's instance represents a session with the POKEDEXDB, allowing you to query the database. This class contains all DbSets, constraints, and entities for the POKEDEXDB. It is referenced via a Repository pattern within Pokedex Repository.</div>
<h3>Models (Entities)</h3>
<h3>Scaffold-DbContext</h3>
<div>EntityFrameworkCore provides developers with a handy command to automatically generate the necessary DBContext and models given parameters.</div>
<div><em>Scaffold-DbContext "Data Source=(localdb)\\MSSQLLocalDB;initial catalog=POKEDEXDB;integrated security=True;" Microsoft.EntityFrameworkCore.SqlServer -UseDatabaseNames -Tables tlkpAbility, tlkpCategory, tlkpNationalDex, tlkpPokeball, tlkpType, tblMyPokedex -OutputDir Models -ContextDir . -Force</em></div>