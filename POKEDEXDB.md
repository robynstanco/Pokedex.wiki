<div>This database houses the data for the NationalDex Pokémon, their characteristics, and keeps track of a personal Pokédex.</div>
<h3>Lookups</h3>
<table>
  <caption><strong>tlkpAbility, tlkpCategory, tlkpType</strong></caption>
  <tr>
    <th>Name</th>
    <th>Data Type</th>
    <th>Is Primary Key</th>
  </tr>
  <tr>
    <td>Id</td>
    <td>int</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Name</td>
    <td>varchar(MAX)</td>
    <td>No</td>
  </tr>
</table>
<br/>
<table>
  <caption><strong>tlkpPokeball</strong></caption>
  <tr>
    <th>Name</th>
    <th>Data Type</th>
    <th>Is Primary Key</th>
  </tr>
  <tr>
    <td>Id</td>
    <td>int</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Name</td>
    <td>varchar(MAX)</td>
    <td>No</td>
  </tr>
  <tr>
    <td>ImageURL</td>
    <td>varchar(MAX)</td>
    <td>No</td>
  </tr>
</table>
<br/>
<table>
  <caption><strong>tlkpNationalDex</strong></caption>
  <tr>
    <th>Name</th>
    <th>Data Type</th>
    <th>Is Primary Key</th>
    <th>Constraints</th>
  </tr>
  <tr>
    <td>Id</td>
    <td>int</td>
    <td>Yes</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Name</td>
    <td>varchar(MAX)</td>
    <td>No</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Japanese Name</td>
    <td>varchar(MAX), nullable</td>
    <td>No</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>varchar(MAX), nullable</td>
    <td>No</td>
    <td>None</td>
  </tr>
  <tr>
    <td>CategoryId</td>
    <td>int, nullable</td>
    <td>No</td>
    <td>Foreign Key on tlkpCategory.Id</td>
  </tr>
  <tr>
    <td>TypeOneId</td>
    <td>int, nullable</td>
    <td>No</td>
    <td>Foreign Key on tlkpType.Id</td>
  </tr>
  <tr>
    <td>TypeTwoId</td>
    <td>int, nullable</td>
    <td>No</td>
    <td>Foreign Key on tlkpType.Id</td>
  </tr>
  <tr>
    <td>AbilityId</td>
    <td>int, nullable</td>
    <td>No</td>
    <td>Foreign Key on tlkpAbility.Id</td>
  </tr>
  <tr>
    <td>HiddenAbilityId</td>
    <td>int, nullable</td>
    <td>No</td>
    <td>Foreign Key on tlkpAbility.Id</td>
  </tr>
  <tr>
    <td>ImageURL</td>
    <td>varchar(MAX), nullable</td>
    <td>No</td>
    <td>None</td>
  </tr>
  <tr>
    <td>HeightInInches</td>
    <td>int</td>
    <td>No</td>
    <td>None</td>
  </tr>
  <tr>
    <td>WeightInPounds</td>
    <td>int</td>
    <td>No</td>
    <td>None</td>
  </tr>
</table>
<h3>Tables</h3>
<table>
  <caption><strong>tblMyPokedex</strong></caption>
  <tr>
    <th>Name</th>
    <th>Data Type</th>
    <th>Is Primary Key</th>
    <th>Constraints</th>
  </tr>
  <tr>
    <td>Id</td>
    <td>uniqueidentifier</td>
    <td>Yes</td>
    <td>None</td>
  </tr>
  <tr>
    <td>PokemonId</td>
    <td>int</td>
    <td>No</td>
    <td>Foreign Key on tlkpNationalDex.Id</td>
  </tr>
  <tr>
    <td>Nickname</td>
    <td>varchar(MAX), nullable</td>
    <td>No</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Level</td>
    <td>int</td>
    <td>No</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Sex</td>
    <td>bit, nullable</td>
    <td>No</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Date</td>
    <td>Date, nullable</td>
    <td>No</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Location</td>
    <td>varchar(MAX), nullable</td>
    <td>No</td>
    <td>None</td>
  </tr>
  <tr>
    <td>PokeballId</td>
    <td>int</td>
    <td>No</td>
    <td>Foreign Key on tlkpPokeball.Id</td>
  </tr>
</table>
<h3>Scripts</h3>
<div>Populate*.sql files are used to seed the database. Insert commands are used to insert the data into the correct tables/lookups. Post deployment script is run on publish, which calls the Populate* files</div>