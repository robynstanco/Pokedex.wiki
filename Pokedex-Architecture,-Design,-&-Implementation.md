<h2>POKEDEXDB</h2>
<div>This database houses the data for the NationalDex Pokémon, their characteristics, and keeps track of a personal Pokédex.</div>
<h3>Lookups</h3>
<div style="display: flex;">
<table>
  <caption><strong>tlkpAbility</strong></caption>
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
  <caption><strong>tlkpCategory</strong></caption>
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
</div>
<h3>Tables</h3>
<h3>Scripts</h3>