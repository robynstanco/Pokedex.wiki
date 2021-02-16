<h2>POKEDEXDB</h2>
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
    <td>ImageURL</td>
    <td>varchar(MAX), nullable</td>
    <td>No</td>
    <td>None</td>
  </tr>
</table>
<h3>Tables</h3>
<h3>Scripts</h3>