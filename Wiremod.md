In this section you will find information about wiremod inputs and outputs on some cap devices. Information about wiremod expression2 functions you can look [here](expression2/), about chips [here](expression2-chips/).

* * *

### Contents

<a name="sg"></a>
*   **Stargates**
    *   [General inputs and outputs](#sg)
    *   [SG1 and Infinity](#sg1)
    *   [Movie](#sgm)
    *   [Atlantis](#sga)
    *   [Supergate](#sgs)
    *   [Universe](#sgu)
*   **DHD's (Dial Home Devices)**
    *   [General inputs](#dhd)
    *   [SG1 and Concept](#sg1)
    *   [Atlantis](#sga)
*   [**Stargate Iris**](#iris)
*   [**Stargate Iris Computer**](#iris_pc)

* * *

### Stargate - General inputs and outputs

<table>
  <tbody>
    <tr>
      <td colspan="2"><h3>Wire inputs</h3></td>
    </tr>
    <tr>
      <td>Dial Address</td>
      <td>Dial address by old method, (for example - with wired keyboard).</td>
    </tr>
    <tr>
      <td>Dial String [STRING]</td>
      <td>Set address what you want to dial (string).</td>
    </tr>
    <tr>
      <td>Dial Mode</td>
      <td>Set dialling mode, slow/fast/nox - 0/1/2.</td>
    </tr>
    <tr>
      <td>Start String Dial</td>
      <td>Start dialling with current dial string value and dial mode.</td>
    </tr>
    <tr>
      <td>Close</td>
      <td>Closes stargate or abort dialling.</td>
    </tr>
    <tr>
      <td>Disable Autoclose</td>
      <td>Disable auto-close stargate after passing through them.</td>
    </tr>
    <tr>
      <td>Set Point of Origin</td>
      <td>force set point of origin for stargate (without depending is there dhd or not), 1 - earth, 2 - abydos. Note: stargate universe, atlantis and supergate don't have this input. Also for orlin and tollan stargates we can see different only on vgui menu or with e2 screens.</td>
    </tr>
    <tr>
      <td>Disable Menu</td>
      <td>Disables stargate dial menu.</td>
    </tr>
    <tr>
      <td>Transmit [STRING]</td>
      <td>Transmit some value to target stargate.</td>
    </tr>
    <tr>
      <td>Activate chevron numbers [STRING]</td>
      <td>Specify a string with the activation of all chevrons (active or not), this field can be used to activate the chevrons with e2 in various combinations. Note: Supergate, orlin and universe stargates don't have this input.</td>
    </tr>
    <tr>
      <td colspan="2"><h3>Wire outputs</h3></td>
    </tr>
    <tr>
      <td>Active</td>
      <td>Returns 1 when gate activated.</td>
    </tr>
    <tr>
      <td>Open</td>
      <td>Returns 1 when gate is open.</td>
    </tr>
    <tr>
      <td>Inbound</td>
      <td>Returns 1 when gate has inbound connection. Note: orlin gate do not have this output.</td>
    </tr>
    <tr>
      <td>Chevron</td>
      <td>Return value with number of activated chevrons. Note: supergate do not have this output.</td>
    </tr>
    <tr>
      <td>Chevron Locked</td>
      <td>Return 1 if this is last chevron and it locked. Note: supergate do not have this output.</td>
    </tr>
    <tr>
      <td>Chevrons [STRING]</td>
      <td>Return string with status of all chevrons (activated or not), this field should be used for a visual indicator of chevrons activation with e2. Note: Supergate, orlin and universe stargates don't have this output.</td>
    </tr>
    <tr>
      <td>Earth Point of Origin</td>
      <td>Return 1 if will be used earth point of origin (for e2 screens). Note: stargate universe, atlantis and supergate don't have this output.</td>
    </tr>
    <tr>
      <td>Dialing Address [STRING]</td>
      <td>Return current dialling (outbound) or dialled (inbound) address.</td>
    </tr>
    <tr>
      <td>Dialing Mode</td>
      <td>Return dialling mode (not active/slow/fast/nox - -1/0/1/2). Inbound always shows as fast.</td>
    </tr>
    <tr>
      <td>Dialing Symbol [STRING]</td>
      <td>Return current dialling symbol, only has an effect in outbound dialling. Note: Supergate and orlin stargates don't have this output.</td>
    </tr>
    <tr>
      <td>Dialed Symbol [STRING]</td>
      <td>Return current dialled symbol (what locked on chevron). Note: Supergate and orlin stargates don't have this output.</td>
    </tr>
    <tr>
      <td>Received [STRING]</td>
      <td>Return value what received from target gate (Transmit).</td>
    </tr>
  </tbody>
</table>

<a name="sg1"></a>
## Stargate SG1/Infinity - Additional inputs and outputs

<table>
  <tbody>
    <tr>
      <td colspan="2"><h3>Wire inputs</h3></td>
    </tr>
    <tr>
      <td>Rotate Ring</td>
      <td>Run the rotation of the ring. Modes: 1 - rotate every time in new direction. 2 - rotate clockwise. 3 - rotate counterclockwise.</td>
    </tr>
    <tr>
      <td>Ring Speed Mode</td>
      <td>Set ring speed mode, 0 (default) = 50%, -1 = 25%, 1 = 100% (normal), 2 = 150%, 3 = 200%. Only works with Rotate Ring input.</td>
    </tr>
    <tr>
      <td>Chevron Encode</td>
      <td>Encode chevron with current symbol on ring.</td>
    </tr>
    <tr>
      <td>Chevron 7 Lock</td>
      <td>Lock Chevron 7 with current symbol on ring and open gate if all correct.</td>
    </tr>
    <tr>
      <td>Encode Symbol [STRING]</td>
      <td>Similar to Chevron Encode, but it will automatically rotate ring, then stop with entered symbol and encode chevron.</td>
    </tr>
    <tr>
      <td>Lock Symbol [STRING]</td>
      <td>Similar to Chevron 7 Lock, but it will automatically rotate ring, then stop with entered symbol and lock last chevron.</td>
    </tr>
    <tr>
      <td>SGC Type</td>
      <td>Set SGC Type, will be different sounds, chev7 lock animation and different inbound sequence. Note: this input can be saved with gatespawner.</td>
    </tr>
    <tr>
      <td colspan="2"><h3>Wire outputs</h3></td>
    </tr>
    <tr>
      <td>Ring Symbol [STRING]</td>
      <td>Show current symbol letter (what on chevron 7).</td>
    </tr>
    <tr>
      <td>Ring Rotation</td>
      <td>Show ring rotation status, 0 - idle, 1 - clockwise, -1 - counter-clockwise rotation.</td>
    </tr>
    <tr>
      <td>SGC Type</td>
      <td>Return SGC Type stage.</td>
    </tr>
  </tbody>
</table>

<a name="sgm"></a>
## Stargate Movie - Additional inputs and outputs

<table>
  <tbody>
    <tr>
      <td colspan="2"><h3>Wire inputs</h3></td>
    </tr>
    <tr>
      <td>Chevron Light</td>
      <td>Enables chevron light when locked. Note: this input can be saved with gatespawner.</td>
    </tr>
    <tr>
      <td>Classic Mode</td>
      <td>Enables classic mode of gate - it will have combined sequences like sg1 + movie chevron lock order. Note: this input can be saved with gatespawner.</td>
    </tr>
    <tr>
      <td>Rotate Ring</td>
      <td>Run the rotation of the ring. Modes: 1 - rotate every time in new direction. 2 - rotate clockwise. 3 - rotate counterclockwise.</td>
    </tr>
    <tr>
      <td>Ring Speed Mode</td>
      <td>Set ring speed mode, 0 (default) = 50%, -1 = 25%, 1 = 100% (normal), 2 = 150%, 3 = 200%. Only works with Rotate Ring input.</td>
    </tr>
    <tr>
      <td>Chevron Encode</td>
      <td>Encode chevron with current symbol on ring.</td>
    </tr>
    <tr>
      <td>Chevrons Lock</td>
      <td>Lock all chevrons with current symbol on ring (must take the value from the output "Ring Chev7 Symbol [STRING]") and open gate if all correct.</td>
    </tr>
    <tr>
      <td>Encode Symbol [STRING]</td>
      <td>Similar to Chevron Encode, but it will automatically rotate ring, then stop with entered symbol and encode chevron.</td>
    </tr>
    <tr>
      <td>Lock Symbol [STRING]</td>
      <td>Similar to Chevrons Lock, but it will automatically rotate ring, then stop with entered symbol and lock all chevrons.</td>
    </tr>
    <tr>
      <td>SGC Type</td>
      <td>Set SGC Type, will be different sounds, chev7 lock animation and different inbound sequence. Affect only with classic mode. Note: this input can be saved with gatespawner.</td>
    </tr>
    <tr>
      <td colspan="2"><h3>Wire outputs</h3></td>
    </tr>
    <tr>
      <td>Ring Symbol [STRING]</td>
      <td>Show current symbol letter on chevron what need encode.</td>
    </tr>
    <tr>
      <td>Ring Rotation</td>
      <td>Show ring rotation status, 0 - idle, 1 - clockwise, -1 - counter-clockwise rotation.</td>
    </tr>
    <tr>
      <td>Ring Chev7 Symbol [STRING]</td>
      <td>Show current symbol letter on chevron 7 (top).</td>
    </tr>
    <tr>
      <td>SGC Type</td>
      <td>Return SGC Type stage.</td>
    </tr>
  </tbody>
</table>

<a name="sga"></a>
## Stargate Atlantis - Additional inputs and outputs

<table>
  <tbody>
    <tr>
      <td colspan="2"><h3>Wire inputs</h3></td>
    </tr>
    <tr>
      <td>Turn on ring light</td>
      <td>Turning on all symbols (lights) on the ring.</td>
    </tr>
    <tr>
      <td>Atlantis Type</td>
      <td>Set Atlantis Type, will be half brightness of ring light when gate inactive.</td>
    </tr>
    <tr>
      <td colspan="2"><h3>Wire outputs</h3></td>
    </tr>
    <tr>
      <td>Active Glyph</td>
      <td>Return active glyph number, needed mostly for e2 chips.</td>
    </tr>
    <tr>
      <td>Atlantis Type</td>
      <td>Return Atlantis Type stage.</td>
    </tr>
  </tbody>
</table>

<a name="sgs"></a>
## Stargate Supergate - Additional outputs

<table>
  <tbody>
    <tr>
      <td colspan="2"><h3>Wire outputs</h3></td>
    </tr>
    <tr>
      <td>Active Segment</td>
      <td>Return current active segment number, from 0 to 72.</td>
    </tr>
  </tbody>
</table>

<a name="sgu"></a>
##Stargate Universe - Additional inputs and outputs

<table>
  <tbody>
    <tr>
      <td colspan="2"><h3>Wire inputs</h3></td>
    </tr>
    <tr>
      <td>Rotate Ring</td>
      <td>Run the rotation of the ring. Modes: 1 - rotate every time in new direction. 2 - rotate clockwise. 3 - rotate counterclockwise.</td>
    </tr>
    <tr>
      <td>Ring Speed Mode</td>
      <td>Set ring speed mode, 0 (default) = 50%, 1 = 100% (normal). Only works with Rotate Ring input.</td>
    </tr>
    <tr>
      <td>Encode Symbol</td>
      <td>Encode current symbol on top of ring.</td>
    </tr>
    <tr>
      <td>Symbols Lock</td>
      <td>Encode last symbol and open gate if all correct.</td>
    </tr>
    <tr>
      <td>Force Encode Symbol [STRING]</td>
      <td>Similar to Encode Symbol, but it will automatically rotate ring, then stop with entered symbol and encode it.</td>
    </tr>
    <tr>
      <td>Force Lock Symbol [STRING]</td>
      <td>Similar to Symbols Lock, but it will automatically rotate ring, then stop with entered symbol and lock all symbols.</td>
    </tr>
    <tr>
      <td>Inbound Symbols</td>
      <td>Enable symbols light on inbound connection. 1 - dialed symbols, 2 - all symbols.</td>
    </tr>
    <tr>
      <td>Activate Chevrons</td>
      <td>Activate all chevrons light (from 1 to 9).</td>
    </tr>
    <tr>
      <td>Activate All Symbols</td>
      <td>Activate all symbols light.</td>
    </tr>
    <tr>
      <td>Activate Symbols [STRING]</td>
      <td>Activate entered symbols light, can contains few symbols.</td>
    </tr>
    <tr>
      <td>Activate Symbols Sound</td>
      <td>If will set to 1, then will be symbol lock sound when using input Activate Symbols [STRING].</td>
    </tr>
    <tr>
      <td colspan="2"><h3>Wire outputs</h3></td>
    </tr>
    <tr>
      <td>Ring Symbol [STRING]</td>
      <td>Show current symbol letter on ring what need encode.</td>
    </tr>
    <tr>
      <td>Ring Rotation</td>
      <td>Show ring rotation status, 0 - idle, 1 - clockwise, -1 - counter-clockwise rotation.</td>
    </tr>
  </tbody>
</table>

<a name="dhd"></a>
## DHD's (Dial Home Devices) - General inputs

<table>
  <tbody>
    <tr>
      <td colspan="2"><h3>Wire inputs</h3></td>
    </tr>
    <tr>
      <td>Press Button</td>
      <td>Press dhd button by key code. (for example - with wired keyboard).</td>
    </tr>
    <tr>
      <td>Disable Menu</td>
      <td>Disables dhd menu, so you can only press buttons on it.</td>
    </tr>
    <tr>
      <td>Disable Glyphs</td>
      <td>Disabled draw letters on glyphs.</td>
    </tr>
    <tr>
      <td>Wire Disable DHD Sound</td>
      <td>Disable sound when pressing buttons using input Press Button.</td>
    </tr>
  </tbody>
</table>

<a name="dhd_sg1"></a>
## SG1/Concept DHD's - Additional inputs

<table>
  <tbody>
    <tr>
      <td colspan="2"><h3>Wire inputs</h3></td>
    </tr>
    <tr>
      <td>Disable Ring Rotation</td>
      <td>Disables stargate ring rotation when pressing buttons on dhd.</td>
    </tr>
  </tbody>
</table>

<a name="dhd_sga"></a>
## Atlantis DHD's - Additional inputs

<table>
  <tbody>
    <tr>
      <td colspan="2"><h3>Wire inputs</h3></td>
    </tr>
    <tr>
      <td>Slow Mode</td>
      <td>Enables slow dial mode when pressing buttons on dhd with atlantis stargate.</td>
    </tr>
  </tbody>
</table>

<a name="iris"></a>
## Stargate Iris - Wire inputs and outputs

<table>
  <tbody>
    <tr>
      <td colspan="2"><h3>Wire inputs</h3></td>
    </tr>
    <tr>
      <td>Activate</td>
      <td>Activate (close) iris on stargate.</td>
    </tr>
    <tr>
      <td>Toggle</td>
      <td>Toggle (open if closed, close if opened) iris on stargate.</td>
    </tr>
    <tr>
      <td colspan="2"><h3>Wire outputs</h3></td>
    </tr>
    <tr>
      <td>Activated</td>
      <td>Returns 1 when iris is activated (closed).</td>
    </tr>
  </tbody>
</table>

<a name="iris_pc"></a>
## Stargate Iris Computer - Wire inputs and outputs

<table>
  <tbody>
    <tr>
      <td colspan="2"><h3>Wire inputs</h3></td>
    </tr>
    <tr>
      <td>Iris Control</td>
      <td>If set to 1 or higher - will activate (close) iris, if 0 or less then deactivate (open).</td>
    </tr>
    <tr>
      <td>GDO Status</td>
      <td>Override GDO status when receive code. This useful for e2 chips if use own code table in e2, not in iris computer. Stages: 1 - valid, 0 - no action (invalid), -1 - send wrong stage to gdo if used option "Don't Auto-Open" after some time.</td>
    </tr>
    <tr>
      <td>GDO Text [STRING]</td>
      <td>Override GDO text when receive code or when send stage with "Don't Auto-Open" option.</td>
    </tr>
    <tr>
      <td>Auto-close</td>
      <td>Auto close iris on inbound connection.</td>
    </tr>
    <tr>
      <td>Don't Auto-Open</td>
      <td>Disabled automatic open iris when entered correct code.</td>
    </tr>
    <tr>
      <td>Don't Auto-Open</td>
      <td>Disabled automatic open iris when entered correct code.</td>
    </tr>
    <tr>
      <td>Close time</td>
      <td>Automatically close the iris after specified number of seconds on entering the correct code.</td>
    </tr>
    <tr>
      <td>Disable Menu Mode</td>
      <td>Disables menu on iris computer. 1 - disable for all except owner, 2 - disabled for all.</td>
    </tr>
    <tr>
      <td colspan="2"><h3>Wire outputs</h3></td>
    </tr>
    <tr>
      <td>Incoming Wormhole</td>
      <td>Returns 1 if this is incoming connection.</td>
    </tr>
    <tr>
      <td>Code Status</td>
      <td>Return 1 if code is correct.</td>
    </tr>
    <tr>
      <td>Gate Active</td>
      <td>Return 1 if gate active.</td>
    </tr>
    <tr>
      <td>Received Code</td>
      <td>Return code what received from gdo through stargate.</td>
    </tr>
    <tr>
      <td>Code Description [STRING]</td>
      <td>Return description of received code.</td>
    </tr>
    <tr>
      <td>Iris Active</td>
      <td>Return 1 if iris activated (closed).</td>
    </tr>
    <tr>
      <td>Busy</td>
      <td>Return 1 if iris computer is busy and can't receive codes at this moment.</td>
    </tr>
  </tbody>
</table>