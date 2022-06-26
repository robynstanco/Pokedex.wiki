<div>The data project utilizes EntityFrameworkCore as an ORM to convert MS SQL database tables into hard typed entity objects.</div>
<h3>POKEDEXDBContext</h3>
<div>This class inherits from DbContext, who's instance represents a session with the POKEDEXDB, allowing you to query the database. This class contains all DbSets, constraints, and entities for the POKEDEXDB. It is referenced via a Repository pattern within Pokedex Repository.</div>
<h3>Models (Entities)</h3>
<table>
  <caption><strong>tblMyPokedex</strong></caption>
  <tr>
    <th>Name</th>
    <th>Data Type</th>
  </tr>
  <tr>
    <td>Id</td>
    <td>Guid</td>
  </tr>
  <tr>
    <td>PokemonId</td>
    <td>int</td>
  </tr>
  <tr>
    <td>Nickname</td>
    <td>string</td>
  </tr>
  <tr>
    <td>Level</td>
    <td>int?</td>
  </tr>
  <tr>
    <td>Sex</td>
    <td>int?</td>
  </tr>
  <tr>
    <td>Date</td>
    <td>DateTime?</td>
  </tr>
  <tr>
    <td>Location</td>
    <td>string</td>
  </tr>
  <tr>
    <td>PokeballId</td>
    <td>int</td>
  </tr>
  <tr>
    <td>Pokeball</td>
    <td>tlkpPokeball</td>
  </tr>
  <tr>
    <td>Pokemon</td>
    <td>tlkpNationalDex</td>
  </tr>
</table>
<table>
  <caption><strong>tlkpAbility</strong></caption>
  <tr>
    <th>Name</th>
    <th>Data Type</th>
  </tr>
  <tr>
    <td>Id</td>
    <td>int</td>
  </tr>
  <tr>
    <td>Name</td>
    <td>string</td>
  </tr>
  <tr>
    <td>tlkpNationalDexAbility</td>
    <td>ICollection of tlkpNationalDex</td>
  </tr>
  <tr>
    <td>tlkpNationalDexHiddenAbility</td>
    <td>ICollection of tlkpNationalDex</td>
  </tr>
</table>
<table>
  <caption><strong>tlkpCategory</strong></caption>
  <tr>
    <th>Name</th>
    <th>Data Type</th>
  </tr>
  <tr>
    <td>Id</td>
    <td>int</td>
  </tr>
  <tr>
    <td>Name</td>
    <td>string</td>
  </tr>
  <tr>
    <td>tlkpNationalDex</td>
    <td>ICollection of tlkpNationalDex</td>
  </tr>
</table>
todo
<table>
  <caption><strong>tlkpPokeball</strong></caption>
  <tr>
    <th>Name</th>
    <th>Data Type</th>
  </tr>
  <tr>
    <td>Id</td>
    <td>int</td>
  </tr>
  <tr>
    <td>Name</td>
    <td>string</td>
  </tr>
  <tr>
    <td>ImageURL</td>
    <td>string</td>
  </tr>
<tr>
    <td>tbkMyPokedex</td>
    <td>ICollection of tblMyPokedex</td>
  </tr>
</table>
<table>
  <caption><strong>tlkpType</strong></caption>
  <tr>
    <th>Name</th>
    <th>Data Type</th>
  </tr>
  <tr>
    <td>Id</td>
    <td>int</td>
  </tr>
  <tr>
    <td>Name</td>
    <td>string</td>
  </tr>
  <tr>
    <td>tlkpNationalDexTypeOne</td>
    <td>ICollection of tlkpNationalDex</td>
  </tr>
  <tr>
    <td>tlkpNationalDexTypeTwo</td>
    <td>ICollection of tlkpNationalDex</td>
  </tr>
</table>
<h3>Scaffold-DbContext</h3>
<div>EntityFrameworkCore provides developers with a handy command to automatically generate the necessary DBContext and models given parameters.</div>
<div><em>Scaffold-DbContext "Data Source=(localdb)\\MSSQLLocalDB;initial catalog=POKEDEXDB;integrated security=True;" Microsoft.EntityFrameworkCore.SqlServer -UseDatabaseNames -Tables tlkpAbility, tlkpCategory, tlkpNationalDex, tlkpPokeball, tlkpType, tblMyPokedex -OutputDir Models -ContextDir . -Force</em></div>