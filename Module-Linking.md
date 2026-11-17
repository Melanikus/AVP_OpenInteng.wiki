# Module Linking

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe), build fdd56224. Behaviour is traced from inteng's own code.

<p>Telling the game which rooms it may draw from where. Checked line by line against inteng, tested on your levels.</p>

### What it is for

<p>An AvP level is split into <b>modules</b>: box-shaped volumes that never overlap. Standing in a module, the game draws only the
modules <b>linked</b> to it; that is what keeps a big level fast. Module Linking is where each module's list is made, by hand or
with <b>AutoLink</b>. Fox's rule of thumb: keep 1000 to 1500 polygons linked in at any one time.</p>

### The colours

<img src="images/branchopen.png" alt="Module Linking on Invasion: a base, a link, and a branch made on a door" width="1008">

Invasion: gARAGDOR as base, a branch on a door module, the room behind it inside the branch.
<ol><li value="1">The base module (blue): the one whose links you are editing.</li><li value="2">A link that holds a branch (green): a door module.</li><li value="3">The module inside the branch (yellow): drawn by the game only while that door is open.</li><li value="4">What the last command did.</li></ol>

<div><table><thead><tr><th>Colour</th><th>Meaning</th></tr></thead><tbody><tr><td>White lines</td><td>Not linked to the base: the game won't draw it from there.</td></tr><tr><td>Purple</td><td>A module you picked (click). It stays purple until a link command uses it; a picked module is purple even if it is on a branch.</td></tr><tr><td>Blue</td><td>The <b>base</b>: the module whose list you are editing (<kbd>S</kbd>).</td></tr><tr><td>Yellow</td><td>Linked to the base.</td></tr><tr><td>Green</td><td>A link that holds a <b>branch</b>, open in the editor (its rooms shown).</td></tr><tr><td>Red</td><td>A branch closed in the editor (its rooms hidden).</td></tr></tbody></table></div>

### Linking by hand

<ol><li><b>Mode, Module Linking</b>. The level turns into white lines. Your picks and switches from last time are cleared, as inteng does.</li>
<li>Click a module (purple), press <kbd>S</kbd>: it becomes the <b>base</b> (blue); its links show yellow.</li>
<li>Click a white module and press <kbd>N</kbd>: linked (yellow). Click a linked one and <kbd>D</kbd>: unlinked. <kbd>Shift</kbd>+click
picks several; <kbd>Delete</kbd>+click un-picks one.</li>
<li>Doors and lifts are picked like any module. You can click a module from outside it.</li>
<li>Pick the next base and repeat. <kbd>Shift+S</kbd> follows the camera (the module you stand in becomes the base); <kbd>S</kbd> stops it.</li>
<li>The <b>right mouse button</b> opens the link menu at the pointer.</li>
<li>Leave with <b>Mode, Exit</b>, then save: from the next build Exit saves the links by itself, as inteng did.</li></ol>

### Branches: rooms seen through a door

<p>A <b>branch</b> is a link on a <b>door module</b> that carries its own list: the rooms behind that door. In the game, while the door is
<b>open</b> (from the moment it starts opening until it is fully shut) those rooms are drawn; while it is <b>closed</b> they are skipped.
Only proximity doors, switch doors and lift doors ever open, so put branches on door modules: a branch on anything else counts as closed
forever.</p>
<ol><li>With the corridor as base, click the door module, press <kbd>B</kbd> (<b>Link, Branch</b>): the door turns green.</li>
<li>Click the room behind the door and press <kbd>N</kbd>: it goes <b>into the branch</b> (yellow).</li>
<li><kbd>C</kbd> closes the branch (red): its rooms are hidden and the next <kbd>N</kbd> links <b>after</b> the door instead. <kbd>O</kbd>
opens it again. <b>Branch, View / Hide</b> only show or hide a branch's rooms.</li></ol>

<img src="images/branchclosed.png" alt="The same branch closed (C)" width="1008">

The same branch closed with C: the door red, the room behind it no longer shown.
<ol><li value="1">The branch closed: the door module turns red and its rooms are no longer shown (white).</li></ol>

<p>Green and red are editing states: in the game, open and closed is the door's own state. Links go one way: what the room behind the
door can see is set when that room is the base; <b>AutoLink, Add Reverse Links</b> copies links back the other way.</p>

### AutoLink

<img src="images/autolink.png" alt="AutoLink &gt; Environment running on Invasion" width="1008">

AutoLink, Environment on Invasion: the doorway pictures fill the corner as they are taken.
<ol><li value="1">The counter (the module being linked) and &quot;Right click to cancel&quot;, as inteng shows them.</li><li value="2">The doorway pictures, each in its tile, filling from the bottom right as they are taken: every module in its own colour.</li><li value="3">The view stays live: you can keep looking around while it runs.</li></ol>

<p>AutoLink works the links out by itself, inteng's way: for each module it stands the camera in every doorway to a neighbour and takes
pictures (straight through, four turned, two shifted), with every module drawn in its own colour; every module seen is linked. A door's
rooms are pictured again through the door and go in as that door's <b>branch</b>, closed. It runs on its own: the view stays live, the
pictures fill the bottom-right corner, and a <b>right click</b> stops it before the next module. A whole level takes seconds.</p>
<ul><li><b>Module</b> / <b>Environment</b>: the picked modules / every module, keeping their links and adding what is seen.</li>
<li><b>Module (delete old)</b> / <b>Environment (delete old)</b>: wipe their links first, then rebuild them.</li>
<li><b>Delete Links: Module / Environment</b>: wipe without linking; Environment asks first.</li>
<li><b>Load from file</b>: takes saved views from a <code>.mlf</code> beside the level, one picture per view.</li>
<li><b>Set Visibility</b>: a distance in metres beyond which a seen module isn't linked.</li>
<li><b>Add Reverse Links</b>: Module / Environment.</li></ul>
<p>inteng's AutoLink only works on a 16-bit display (it reads the pictures back as 16-bit colours); ours reads them in 32-bit and works on
any PC. inteng showed only the counter; the pictures in the corner are ours.</p>

### Seeing how much is linked

<p><b>Base, Show All</b> colours every module by how many polygons it has linked in, with the legend until <kbd>Esc</kbd> or a click:
0-1199 green, 1200-1499 blue, 1500-1999 orange, 2000 and up red.</p>

### Keys

<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>Left click</kbd></td><td>Pick the module under the pointer</td></tr><tr><td><kbd>Shift+click / Delete+click</kbd></td><td>Add a pick / take one off</td></tr><tr><td><kbd>S</kbd></td><td>Set the picked module as the base</td></tr><tr><td><kbd>Shift+S</kbd></td><td>Follow the camera (S stops it)</td></tr><tr><td><kbd>N</kbd></td><td>Normal link</td></tr><tr><td><kbd>B</kbd></td><td>Branch link</td></tr><tr><td><kbd>D</kbd></td><td>Delete the link</td></tr><tr><td><kbd>C / O</kbd></td><td>Close / open the branch</td></tr><tr><td><kbd>H / U / L</kbd></td><td>Hide the picked modules / un-hide all / un-hide the last</td></tr><tr><td><kbd>V</kbd></td><td>Only draw linked modules</td></tr><tr><td><kbd>J / M</kbd></td><td>View distance up / down</td></tr><tr><td><kbd>7 / 8 / 9 / 0</kbd></td><td>Filled / polyline / filled polyline / mixed</td></tr><tr><td><kbd>Right click</kbd></td><td>The link menu at the pointer</td></tr></tbody></table></div>
<p>On entry, links that name something that isn't a module are cleaned out and the branches renumbered, as inteng does (only Caverns_A
has any).</p>
<details><summary><span>Every menu item and its state</span> <span><b>42</b> work · <b>2</b> not built yet · 1 did nothing in inteng · of 45</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>AutoLink</td><td>Module</td><td><span>Works</span></td></tr><tr><td>AutoLink</td><td>Environment</td><td><span>Works</span></td></tr><tr><td>AutoLink</td><td>Set Visiblity</td><td><span>Works</span></td></tr><tr><td>AutoLink</td><td>Add Reverse Links</td><td><span>Not built yet</span></td></tr><tr><td>AutoLink</td><td>Environment</td><td><span>Works</span></td></tr><tr><td>AutoLink</td><td>Module</td><td><span>Works</span></td></tr><tr><td>AutoLink</td><td>Load from file</td><td><span>Works</span></td></tr><tr><td>AutoLink</td><td>Module (delete old)</td><td><span>Works</span></td></tr><tr><td>AutoLink</td><td>Environment (delete old)</td><td><span>Works</span></td></tr><tr><td>AutoLink</td><td>Delete Links</td><td><span>Not built yet</span></td></tr><tr><td>AutoLink</td><td>Module</td><td><span>Works</span></td></tr><tr><td>AutoLink</td><td>Environment</td><td><span>Works</span></td></tr><tr><td>Link</td><td>Normal</td><td><span>Works</span></td></tr><tr><td>Link</td><td>Branch</td><td><span>Works</span></td></tr><tr><td>Link</td><td>Delete</td><td><span>Works</span></td></tr><tr><td>Branch</td><td>View</td><td><span>Works</span></td></tr><tr><td>Branch</td><td>Hide</td><td><span>Works</span></td></tr><tr><td>Branch</td><td>Close Branch</td><td><span>Works</span></td></tr><tr><td>Branch</td><td>Open Branch</td><td><span>Works</span></td></tr><tr><td>View Mode</td><td>Polyline</td><td><span>Works</span></td></tr><tr><td>View Mode</td><td>Filled Polyline</td><td><span>Works</span></td></tr><tr><td>View Mode</td><td>Filled</td><td><span>Works</span></td></tr><tr><td>View Mode</td><td>Mixed</td><td><span>Works</span></td></tr><tr><td>View Mode</td><td>Toggle View Distance</td><td><span>Works</span></td></tr><tr><td>View Mode</td><td>Only Draw Linked Modules</td><td><span>Works</span></td></tr><tr><td>Base</td><td>Set Current</td><td><span>Works</span></td></tr><tr><td>Base</td><td>Show All</td><td><span>Works</span></td></tr><tr><td>Base</td><td>Show Poly Counts</td><td><span>Works</span></td></tr><tr><td>Base</td><td>Select With Centres</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Hide</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Un-hide last</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Un-hide all</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit + New Adjacencies</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit + All Adjacencies</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Help</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Link with AVP</td><td><span>Did nothing in inteng either</span></td></tr><tr><td></td><td>Normal Link</td><td><span>Works</span></td></tr><tr><td></td><td>Branch Link</td><td><span>Works</span></td></tr><tr><td></td><td>Delete Link</td><td><span>Works</span></td></tr><tr><td></td><td>Close Branch</td><td><span>Works</span></td></tr><tr><td></td><td>Open Branch</td><td><span>Works</span></td></tr><tr><td></td><td>View Branch</td><td><span>Works</span></td></tr><tr><td></td><td>Hide Branch</td><td><span>Works</span></td></tr><tr><td></td><td>Set Base</td><td><span>Works</span></td></tr></tbody></table></div></details>
