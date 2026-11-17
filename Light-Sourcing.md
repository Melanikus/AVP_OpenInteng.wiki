# Light Sourcing

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe), build fdd56224. Behaviour is traced from inteng's own code.

<div>

<img src="images/lighton.png" alt="Light Sourcing: a red light on (an earlier build's picture)" width="1008">

A red light on.
<ol><li value="1">The selected light, in inteng's units: brightness in %, spread in degrees, range in metres.</li></ol>

<img src="images/lightoff.png" alt="The same light toggled off" width="1008">

The same light toggled off.
<ol><li value="1">Toggle only changes which lights count; the level file is not changed until Save Intensities.</li></ol>

</div>
<p>Lighting the level: the editor works out every vertex's light with <b>inteng's own calculation</b>, shadows included; on the stock levels
it gives back the light values the levels store.</p>

### Making lights

<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>D</kbd></td><td>Drop a new light at the camera, facing where you look</td></tr><tr><td><kbd>C</kbd></td><td>Copy the selected light</td></tr><tr><td><kbd>V</kbd></td><td>Paste the copied light at the camera</td></tr><tr><td><kbd>R</kbd></td><td>Remove the selected light</td></tr></tbody></table></div>
<p>Lights can also be placed objects: <b>Object Placement, Create, Light</b> (Bulb, Simple, Mine).</p>

### The job

<ol><li><b>Select, Light</b>, then click near a light: its fields in inteng's units (brightness %, spread in degrees, range in metres).</li>
<li><b>Toggle on/off</b>, <b>Switch all on</b>: which lights count (the level file isn't changed until you save the intensities).</li>
<li><b>Doors, Close / Open</b>: which state of the doors gets lit.</li>
<li><b>Save Intensities for Game</b> (or <b>for Tools</b>) writes every module's vertex light into the level.</li>
<li><b>Edge, Soft</b>: smooths the vertex normals of an object up to an angle.</li></ol>
<div>

<img src="images/doorsopen.png" alt="Doors open" width="1008">

Doors open.

<img src="images/doorsshut.png" alt="Doors closed, as Save Intensities lights them" width="1008">

Doors closed.
<ol><li value="1">Doors closed: drawn shut, and Save Intensities lights them so, as inteng did.</li></ol>

</div>
<details><summary><span>Every menu item and its state</span> <span><b>26</b> work · <b>2</b> not built yet · of 28</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Exit</td><td><span>Not built yet</span></td></tr><tr><td>Mode</td><td>Save Intensities for Game</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Save Intensities for Tools</td><td><span>Works</span></td></tr><tr><td>Doors</td><td>Close</td><td><span>Works</span></td></tr><tr><td>Doors</td><td>Open</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Hide All</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Unhide All</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Toggle on/off</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Switch all on</td><td><span>Works</span></td></tr><tr><td>Select</td><td>Object</td><td><span>Works</span></td></tr><tr><td>Select</td><td>Light</td><td><span>Works</span></td></tr><tr><td>Edge</td><td>Soft</td><td><span>Works</span></td></tr><tr><td>Help</td><td>General</td><td><span>Works</span></td></tr><tr><td>Help</td><td>Screenshot</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit</td><td><span>Not built yet</span></td></tr><tr><td>Mode</td><td>Save Intensities for Game</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Save Intensities for Tools</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Hierarchy</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Sequence</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Hide All</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Unhide All</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Toggle on/off</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Switch all on</td><td><span>Works</span></td></tr><tr><td>Select</td><td>Object</td><td><span>Works</span></td></tr><tr><td>Select</td><td>Light</td><td><span>Works</span></td></tr><tr><td>Edge</td><td>Soft</td><td><span>Works</span></td></tr><tr><td>Help</td><td>General</td><td><span>Works</span></td></tr><tr><td>Help</td><td>Screenshot</td><td><span>Works</span></td></tr></tbody></table></div></details>
