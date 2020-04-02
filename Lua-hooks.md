In this section you will find information about internal CAP lua hooks, special functions and variables. This can be useful for server owners and addon developers. 

**_This section is under construction._**

* * *

### Contents

* [Internal hooks](#hook)
  * [Stargate hooks](#sg)
  * [Misc hooks](#misc)
* [Special functions](#func)
* [Special variables](#var)

* * *

<a name="hook"></a>

### Internal CAP lua hooks

This hooks was created to control the actions of CAP devices. Most hooks should return FALSE for disabled actions, or return NIL. You should never return TRUE in hooks, or this will break all other hooks after it calls your hook. For example this code will prevent you to kill admins with a Naquadah Bomb:

> `-- this calls before kill player by ply:Kill() function hook.Add("StarGate.GateNuke.KillPlayer","GateNuke.Admins",function(ply) if (IsValid(ply) and ply:IsAdmin()) then return false end end)`

> `-- this one calls before damage player/ent in explosion radius. hook.Add("StarGate.GateNuke.DamageEnt","GateNuke.Admins",function(ent) if (IsValid(ent) and ent:IsPlayer() and ent:IsAdmin()) then return false end end)`

<a name="sg"></a>

### Stargate hooks

<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.CanDialGate</b></td>
    </tr>
    <tr>
      <td>Arguments: player, entity</td>
    </tr>
    <tr>
      <td style="text-align: left">This hook called before open dial menu by pressing E on stargate/dhd/mobile dhd etc. Entity is stargate on what player trying to open menu. Return false for disallow.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.CanModifyGate</b></td>
    </tr>
    <tr>
      <td>Arguments: player, entity</td>
    </tr>
    <tr>
      <td>This hook called before open stargate menu for modify gate info. Return false for disallow modifications.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.CanModifyProtectedGate</b></td>
    </tr>
    <tr>
      <td>Arguments: player, entity</td>
    </tr>
    <tr>
      <td>Similar to StarGate.Player.CanModifyGate, except calls when player use gatespawner protected entity. Return false for disallow modifications.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.CanToolOnProtectedGate</b></td>
    </tr>
    <tr>
      <td>Arguments: player, entity, tool name</td>
    </tr>
    <tr>
      <td>This hook called when player trying tool on protected entity. Return true or false for override default stage.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.DialledGate</b></td>
    </tr>
    <tr>
      <td>Arguments: player, entity, address, fast dial, nox dial</td>
    </tr>
    <tr>
      <td>This hook called when player started dial stargate via menu. Return nothing.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.ClosedGate</b></td>
    </tr>
    <tr>
      <td>Arguments: player, entity</td>
    </tr>
    <tr>
      <td>This hook called when player abort dial or close stargate via menu. Return nothing.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Dial</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, target, address, dialmode</td>
    </tr>
    <tr>
      <td>This hook called when someone start dial from stargate to another one. Return false for disallow dial.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.SetGateAddress</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, old address, new address</td>
    </tr>
    <tr>
      <td>This hook called when someone set new address for stargate. Return "" or another address if you want override it.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.SetGateGroup</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, old group, new group</td>
    </tr>
    <tr>
      <td>This hook called when someone set new group for stargate. Return "" or another group if you want override it.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.SetGateName</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, old name, new name</td>
    </tr>
    <tr>
      <td>This hook called when someone set new name for stargate. Return "" or another name if you want override it.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.SetPrivate</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, old value, new value</td>
    </tr>
    <tr>
      <td>This hook called when someone set private stage for stargate. Return true or false if you want override stage.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.SetLocal</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, old value, new value</td>
    </tr>
    <tr>
      <td>This hook called when someone set local stage for stargate. Return true or false if you want override stage. Note: only works with group system type.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.SetGalaxy</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, old value, new value</td>
    </tr>
    <tr>
      <td>This hook called when someone set galaxy stage for stargate. Return true or false if you want override stage. Note: only works with galaxy system type.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.SetBlocked</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, old value, new value</td>
    </tr>
    <tr>
      <td>This hook called when someone set blocked stage for stargate. Return true or false if you want override stage.</td>
    </tr>
  </tbody>
</table>

<a name="misc"></a> 
### Misc hooks

<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.DropWeapon</b></td>
    </tr>
    <tr>
      <td>Arguments: player, weapon</td>
    </tr>
    <tr>
      <td>This hook called when player tried to drop his weapon throuch cap drop weapon function (allow drop weapons feature is settings). Return false for disallow drop this weapon. Note: weapon is entity, not class. Use weapon:GetClass() for this.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.KeyEvent</b></td>
    </tr>
    <tr>
      <td>Arguments: player, name, key, is pressed</td>
    </tr>
    <tr>
      <td>This hook called when player press some special key what registered by cap (ships, malp etc). Return false for disallow pressing or releasing this key.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.KeyPressed</b></td>
    </tr>
    <tr>
      <td>Arguments: player, name, key</td>
    </tr>
    <tr>
      <td>This hook called when player pressed some special key what registered by cap. Return false for disallow pressing this key.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.KeyReleased</b></td>
    </tr>
    <tr>
      <td>Arguments: player, name, key</td>
    </tr>
    <tr>
      <td>This hook called when player released some special key what registered by cap. Return false for disallow releasing this key.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.HandDevice.Push</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, attacker</td>
    </tr>
    <tr>
      <td>This hook called before hand device doing push. Attacked - is owner of weapon, entity - entity what should be pushed. Return false for disallow push this ent.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.GateNuke.KillPlayer</b></td>
    </tr>
    <tr>
      <td>Arguments: entity</td>
    </tr>
    <tr>
      <td>This hook called before kill player by naquadah explosion (used in device like naquadah bomb, tampered zmp etc). Return false for disallow kill player. Please note - player still will die if you didn't return false in StarGate.GateNuke.DamageEnt hook.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.GateNuke.DamageEnt</b></td>
    </tr>
    <tr>
      <td>Arguments: entity</td>
    </tr>
    <tr>
      <td>This hook called before damage entity by naquadah explosion. Return false for disallow damage this ent.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.SatBlast.DamageEnt</b></td>
    </tr>
    <tr>
      <td>Arguments: entity</td>
    </tr>
    <tr>
      <td>This hook called before damage entity or player by ag3 blast wave. Return false for disallow damage this ent.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.BlackHole.RemoveEnt</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, black hole</td>
    </tr>
    <tr>
      <td>This hook called before remove entity or kill player/npc by black hole. Return false for disallow remove this ent.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.BlackHole.PushEnt</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, black hole</td>
    </tr>
    <tr>
      <td>This hook called before push entity by black hole. Return false for disallow push this ent.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Transporter.TeleportEnt</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, transporter</td>
    </tr>
    <tr>
      <td>This hook called before teleport entity/player by asgard transporter. Return false for disallow teleport this ent.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Rings.TeleportEnt</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, rings</td>
    </tr>
    <tr>
      <td>This hook called before teleport entity/player by rings. Return false for disallow teleport this ent.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.AtlantisTransporter.TeleportEnt</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, transporter</td>
    </tr>
    <tr>
      <td>This hook called before teleport entity/player by atlantis transporter. Return false for disallow teleport this ent.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.WraithBomb.Stun</b></td>
    </tr>
    <tr>
      <td>Arguments: player, bomb</td>
    </tr>
    <tr>
      <td>This hook called before stun player by wraith bomb. Return false for disallow stun this player.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.Stun</b></td>
    </tr>
    <tr>
      <td>Arguments: player, attacker</td>
    </tr>
    <tr>
      <td>This hook called before stun player by wraith blaster or ronon gun. Return false for disallow stun this player.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.DarakaWave.Disintegrate</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, darakawave</td>
    </tr>
    <tr>
      <td>This hook called before disintegrate entity/player by dakara wave. Return false for disallow disintegration.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.AntiPrior.Noclip</b></td>
    </tr>
    <tr>
      <td>Arguments: player, anti prior</td>
    </tr>
    <tr>
      <td>This hook called before disable noclip by anti prior device. Return false for prevent disabling noclip for this player.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Bullet</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, bullet, trace</td>
    </tr>
    <tr>
      <td>This hook called when some ent fire bullets (for example after teleportation through event horizon). Return any value for override it. Note: not really sure for what this hook needed.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Harvester.Ent</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, harvester</td>
    </tr>
    <tr>
      <td>This hook called before get player/entity into harvester. Return false for prevent this.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Jumper.KillPlayer</b></td>
    </tr>
    <tr>
      <td>Arguments: player, jumper</td>
    </tr>
    <tr>
      <td>This hook called before kill player near jumper by explosion. Return false for prevent kill player.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.CanModify.Ring</b></td>
    </tr>
    <tr>
      <td>Arguments: player, ring</td>
    </tr>
    <tr>
      <td>This hook called before open edit menu or modify ring. Return false for prevent modify ring.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.Player.CanModify.AtlantisTransporter</b></td>
    </tr>
    <tr>
      <td>Arguments: player, transporter</td>
    </tr>
    <tr>
      <td>This hook called before open edit menu or modify atlantis transporter. Return false for prevent modify atlantis transporter.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.GateSpawner.Spawn</b></td>
    </tr>
    <tr>
      <td>Arguments: classname, spawn info (table), protect</td>
    </tr>
    <tr>
      <td>This hook called before spawn any entity by gatespawner. Return false for prevent spawn.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>StarGate.GateSpawner.SpawnPost</b></td>
    </tr>
    <tr>
      <td>Arguments: entity, spawn info (table)</td>
    </tr>
    <tr>
      <td>This hook called after entity is spawned by gatespawner and all data is applied.</td>
    </tr>
  </tbody>
</table>

<a name="func"></a> 
### Internal CAP special functions

<table>
  <tbody>
    <tr>
      <td><b>entity:CAPOnShieldTouch</b></td>
    </tr>
    <tr>
      <td>Arguments: shield</td>
    </tr>
    <tr>
      <td>This function will be called when CAP shield (from stools) touch your SENT if this functions exists on your SENT. For example this functions used for energy_pulse in cap for prevent going shoots through shield.</td>
    </tr>
  </tbody>
</table>

<a name="var"></a> 
### Internal CAP special variables

<table>
  <tbody>
    <tr>
      <td><b>entity.CAP_EH_NoTouchTeleport</b></td>
    </tr>
    <tr>
      <td>If your SENT has this variable, and it is true, then your SENT will teleport through event horizon on touch without model clipping.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>entity.CAP_EH_NoTouch</b></td>
    </tr>
    <tr>
      <td>If your SENT has this variable, and it is true, then your SENT will never touch event horizon.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>entity.NoAutoClose</b></td>
    </tr>
    <tr>
      <td>If your SENT has this variable, and it is true, then your SENT will not auto close stargate after teleportation through event horizon.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>entity.CAP_NotSave</b></td>
    </tr>
    <tr>
      <td>If your SENT has this variable, and it is true, then your SENT will not be saved with gmod saving system.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>entity.Untouchable</b></td>
    </tr>
    <tr>
      <td>If your SENT has this variable, and it is true, then players can't touch your SENT by physgun/gravgun, can't tool etc.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>entity.GateSpawnerSpawned</b></td>
    </tr>
    <tr>
      <td>Returns true if this entity spawner by gatespawner.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>entity.GateSpawnerProtected</b></td>
    </tr>
    <tr>
      <td>Returns true if this entity protected by gatespawner.</td>
    </tr>
  </tbody>
</table>
<table>
  <tbody>
    <tr>
      <td><b>entity.NoDissolve</b></td>
    </tr>
    <tr>
      <td>If your SENT has this variable, and it is true, then kawoosh will not destroy this entity.</td>
    </tr>
  </tbody>
</table>