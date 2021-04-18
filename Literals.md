## Literals
The compiler supports a number of different literals for constants of different types.

<table>
  <tr>
    <th>Name</th>
    <th>Examples</th>
    <th>Type</th>
  </tr>
  <tr>
    <td>String</td>
    <td>"hello world"</td>
    <td>String</td>
  </tr>
  <tr>
    <td>CName</td>
    <td>n"world"</td>
    <td>CName</td>
  </tr>
  <tr>
    <td>Resource</td>
    <td>r"some/resource.swf"</td>
    <td>ResRef</td>
  </tr>
  <tr>
    <td>TweakDB ID</td>
    <td>t"Vehicle.v_sportbike3_brennan_apollo"</td>
    <td>TweakDBID</td>
  </tr>
  <tr>
    <td>32-bit Integer</td>
    <td>1, 2, 10</td>
    <td>Int32</td>
  </tr>
  <tr>
    <td>64-bit Integer</td>
    <td>1, 2l, 12147483647l</td>
    <td>Int64</td>
  </tr>
  <tr>
    <td>32-bit Unsigned Integer</td>
    <td>1, 2u, 2147483648u</td>
    <td>Uint32</td>
  </tr>
  <tr>
    <td>32-bit Float</td>
    <td>1.0, 2, 10.12</td>
    <td>Float</td>
  </tr>
  <tr>
    <td>64-bit Float</td>
    <td>1.0, 2, 10.234234324d</td>
    <td>Double</td>
  </tr>
</table>
