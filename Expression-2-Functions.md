In this section you will find information about wiremod expression2 CAP functions. 

**_Currently under construction._**

* * *

### Contents

* [General functions](#gen)
* [Stargate functions](#sg)
* [Ring functions](#ring)
* [Atlantis transporter functions](#atl_tp)
* [Asgard transporter functions](#asg_tp)

* * *

<a name="gen"></a>

### General cap expression2 lib functions

This functions should work almost with all cap devices, and will not work on other entities (by security reasons).

<table>
  <tbody>
    <tr>
      <td><b>[number] stargateSystemType</b></td>
    </tr>
    <tr>
      <td>Arguments: none</td>
    </tr>
    <tr>
      <td>Returns 1 if used Group System, 0 if used Galaxy System. This is global function.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[number] stargateIsInJamming</b></td>
    </tr>
    <tr>
      <td>Arguments: [vector] position, optional [entity] player</td>
    </tr>
    <tr>
      <td>Returns 1 if this vector is inside enabled Jamming Device. If passed player agrument, then it will also check for immunity on jamming device.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[number] wirelink:stargateGetWire</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name</td>
    </tr>
    <tr>
      <td>Returns wire output with entered name from device.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[string] wirelink:stargateGetWireString</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name</td>
    </tr>
    <tr>
      <td>Returns wire output with entered name from device like like string.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[vector] wirelink:stargateGetWireVector</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name</td>
    </tr>
    <tr>
      <td>Returns wire output with entered name from device like like e2 vector.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[entity] wirelink:stargateGetWireEntity</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name</td>
    </tr>
    <tr>
      <td>Returns wire output with entered name from device like like entity.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[number] wirelink:stargateGetWireInput</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name</td>
    </tr>
    <tr>
      <td>Returns wire input with entered name from device.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[string] wirelink:stargateGetWireStringInput</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name</td>
    </tr>
    <tr>
      <td>Returns wire input with entered name from device like like string.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[vector] wirelink:stargateGetWireVectorInput</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name</td>
    </tr>
    <tr>
      <td>Returns wire input with entered name from device like like e2 vector.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[entity] wirelink:stargateGetWireEntityInput</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name</td>
    </tr>
    <tr>
      <td>Returns wire input with entered name from device like like entity.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink:stargateSetWire</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name, [number/string/vector/entity] value</td>
    </tr>
    <tr>
      <td>Set wire input with entered name and value.</td>
    </tr>
  </tbody>
</table>

<a name="sg"></a>
### Stargate expression2 lib functions All this function can be used with wirelink or entity (only for owner).

<table>
  <tbody>
    <tr>
      <td><b>[string] wirelink/entity:stargateAddress</b></td>
    </tr>
    <tr>
      <td>Arguments: none</td>
    </tr>
    <tr>
      <td>Returns stargate address.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateSetAddress</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] address</td>
    </tr>
    <tr>
      <td>Set stargate address.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateRandomAddress</b></td>
    </tr>
    <tr>
      <td>Arguments: [number] mode</td>
    </tr>
    <tr>
      <td>Generate new random address and/or name. Modes: 0 - Generate new address and name. 1 - Generate only new address. 2 - Generate only new name.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[string] wirelink/entity:stargateGroup</b></td>
    </tr>
    <tr>
      <td>Arguments: none</td>
    </tr>
    <tr>
      <td>Returns stargate group.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateSetGroup</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] group</td>
    </tr>
    <tr>
      <td>Set stargate group.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[string] wirelink/entity:stargateName</b></td>
    </tr>
    <tr>
      <td>Arguments: none</td>
    </tr>
    <tr>
      <td>Returns stargate name.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateSetName</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name</td>
    </tr>
    <tr>
      <td>Set stargate name.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[number] wirelink/entity:stargatePrivate</b></td>
    </tr>
    <tr>
      <td>Arguments: none</td>
    </tr>
    <tr>
      <td>Returns stargate private status (1 or 0).</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateSetPrivate</b></td>
    </tr>
    <tr>
      <td>Arguments: [number] private</td>
    </tr>
    <tr>
      <td>Set stargate private status. Use 1 or 0.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[number] wirelink/entity:stargateLocal</b></td>
    </tr>
    <tr>
      <td>Arguments: none</td>
    </tr>
    <tr>
      <td>Returns stargate local status (1 or 0).</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateSetLocal</b></td>
    </tr>
    <tr>
      <td>Arguments: [number] local</td>
    </tr>
    <tr>
      <td>Set stargate local status. Use 1 or 0.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[number] wirelink/entity:stargateBlocked</b></td>
    </tr>
    <tr>
      <td>Arguments: none</td>
    </tr>
    <tr>
      <td>Returns stargate blocked status (1 or 0).</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateSetBlocked</b></td>
    </tr>
    <tr>
      <td>Arguments: [number] blocked</td>
    </tr>
    <tr>
      <td>Set stargate blocked status. Use 1 or 0.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>To be continue...</b></td>
    </tr>
  </tbody>
</table>

<a name="ring"></a>
### Rings expression2 lib functions All this function can be used with wirelink or entity (only for owner).

<table>
  <tbody>
    <tr>
      <td><b>[string] wirelink/entity:stargateRingAddress</b></td>
    </tr>
    <tr>
      <td>Arguments: none</td>
    </tr>
    <tr>
      <td>Returns ring address.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateRingSetAddress</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] address</td>
    </tr>
    <tr>
      <td>Set ring address.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateRingDial</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] address</td>
    </tr>
    <tr>
      <td>Dial rings with entered address.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateRingDialClosest</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] address</td>
    </tr>
    <tr>
      <td>Dial closest rings.</td>
    </tr>
  </tbody>
</table>

<a name="atl_tp"></a> 
### Atlantis teleporter expression2 lib functions All this function can be used with wirelink or entity (only for owner).

<table>
  <tbody>
    <tr>
      <td><b>[string] wirelink/entity:stargateAtlantisTPGetName</b></td>
    </tr>
    <tr>
      <td>Arguments: none</td>
    </tr>
    <tr>
      <td>Get atlantis transporter name.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateAtlantisTPSetName</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name</td>
    </tr>
    <tr>
      <td>Set atlantis transporter name.</td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td><b>[number] wirelink/entity:stargateAtlantisTPGetPrivate</b></td>
    </tr>
    <tr>
      <td>Arguments: none</td>
    </tr>
    <tr>
      <td>Returns atlantis transporter private status (1 or 0).</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateAtlantisTPSetPrivate</b></td>
    </tr>
    <tr>
      <td>Arguments: [number] private</td>
    </tr>
    <tr>
      <td>Set atlantis transporter private status. Should be 1 or 0.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>[void] wirelink/entity:stargateAtlantisTPTeleport</b></td>
    </tr>
    <tr>
      <td>Arguments: [string] name</td>
    </tr>
    <tr>
      <td>Teleport to atlantis transporter with entered name. If use empty value ("") then will be used closest transporter (if target transporter is not private).</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>[array] wirelink/entity:stargateAtlantisTPAddressList</b></td>
    </tr>
    <tr>
      <td>Arguments: none</td>
    </tr>
    <tr>
      <td>Return array with all available addresses to dial from this transporter (not include private transporters).</td>
    </tr>
  </tbody>
</table> 

<a name="asg_tp"></a>
### Asgard transporter expression2 lib functions All this function can be used with wirelink or entity (only for owner).

<table>
  <tbody>
    <tr>
      <td><b>[string] wirelink/entity:stargateAsgardTeleport</b></td>
    </tr>
    <tr>
      <td>Arguments: [vector] origin, [vector] destination, [number] props</td>
    </tr>
    <tr>
      <td>Teleport players from origin to destination using asgard transporter. Props should be 1 if you want teleport also props near origin or 0 if only players.</td>
    </tr>
  </tbody>
</table>