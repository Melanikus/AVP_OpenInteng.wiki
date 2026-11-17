# Strategy

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe), build fdd56224. Behaviour is traced from inteng's own code.

<p>Giving things their behaviour: doors, lifts, switches, enemies, generators, messages, objectives. Go in with
<b>Mode, Strategy Data, Normal</b> (or <b>No Textures</b>: the level as white lines, easier to click through).</p>

### Picking and assigning

<ol><li><b>Click</b> an object: it becomes the current object (red), its name and "ID" top left. Objects with a strategy are green.
Icons count too: a V (virtual object), an S (sound), a G (generator), a skull (enemy).</li>
<li><b>Assign Strategy</b> (bar or right click): inteng's <i>Select Strategy</i> window offers only the kinds that object can take. An
object that has one asks <i>"Would you like to replace it?"</i>.</li>
<li>The kind's <b>view</b> opens: its lines, as inteng drew them. Click a line to change it; the keys at the bottom do the rest.
<kbd>Esc</kbd> or a right click ends the view.</li>
<li><b>Edit Strategy</b> opens it again; <b>Copy Strategy</b> to other objects; <b>Delete Strategy</b>; <b>Delete Multiple</b> by kind.</li>
<li><b>Find Object</b> lists every object with a strategy and every virtual object; <b>Find Errors</b> repairs targets that no longer exist.</li></ol>

### The kinds

<div><table><thead><tr><th>Kind</th><th>Taken by</th><th>What it does</th></tr></thead><tbody><tr><td>Door (50)</td><td>a module</td><td>Opens by proximity or by a switch; can start locked.</td></tr><tr><td>Lift (51), Airlock (57)</td><td>a module</td><td>A lift with its doors and call switches.</td></tr><tr><td>Platform Lift (54)</td><td>a placed object</td><td>A platform moving on its track.</td></tr><tr><td>Switch Door (59)</td><td>a module</td><td>A door moved only by its switch.</td></tr><tr><td>Binary Switch (52)</td><td>a placed or virtual object</td><td>On / off, sending a request to one target. Properties (P): timer, delays, wait, toggle, security, rest state, the off message.</td></tr><tr><td>Linked Switch (61)</td><td>a placed or virtual object</td><td>A switch that only works when its linked switches are in the right state.</td></tr><tr><td>Multi Switch (66)</td><td>a virtual object</td><td>One switch, many targets, each with its own request. <span>next build</span></td></tr><tr><td>Area Switch (68)</td><td>a virtual object</td><td>A Multi Switch fired by the player entering its area. <span>coming</span></td></tr><tr><td>Lighting Effects (64)</td><td>a module</td><td>Lights that flicker, pulse or switch.</td></tr><tr><td>Placed Object (62)</td><td>a placed object</td><td>Destructible, pickups, what breaking it sends.</td></tr><tr><td>Fan (75)</td><td>a placed object</td><td>Spins up and down, pushes with its wind.</td></tr><tr><td>Track Object (72 / 80)</td><td>a placed object</td><td>Moves on its track; 80 can be destroyed.</td></tr><tr><td>Hierarchy Object (76)</td><td>a placed hierarchy</td><td>An animated model (Invasion's dropship) and its sequences.</td></tr><tr><td>Enemy (69)</td><td>an enemy</td><td>Its mission (stand, hunt, patrol a path...).</td></tr><tr><td>Generator (79)</td><td>a generator</td><td>Its mission and path for what it makes.</td></tr><tr><td>Mission Objective (70)</td><td>a virtual object</td><td>An objective, its text, and what completing it changes.</td></tr><tr><td>Message (73)</td><td>a virtual object</td><td>A line of text when triggered (and a video, see below).</td></tr><tr><td>Volume of Death (77)</td><td>a virtual object</td><td>A box that kills what enters it.</td></tr><tr><td>Self Destruct (78)</td><td>a virtual object</td><td>The countdown, in seconds.</td></tr></tbody></table></div>
<p>Console (63) and Teleport (67) can be edited when a level already has them, but the game sets nothing up for them: they do nothing in AvP.</p>

### Switches, doors and lifts: making things happen

<img src="images/switchform.png" alt="Strategy: a Binary Switch's view (opslev01 on Genshd1) with P, Switch Properties, open" width="1008">

A Binary Switch's view with its Switch Properties (P) open.
<ol><li value="1">The switch's view: its rest state, mode, off message and target.</li><li value="2">Switch Properties (P): the mode (timer, delays, wait, toggle), security, rest state and what switching off sends.</li><li value="3">The view's keys: E the target's request page, P properties, T change the target.</li></ol>

<ol><li>Give the door (or lift) its strategy. To start it locked, set it so in its view.</li>
<li>Give the switch its strategy (Binary, Linked or Multi). <kbd>T</kbd> then a click picks its <b>target</b> (<kbd>Ctrl</kbd> picks from a list).</li>
<li><kbd>E</kbd> opens the <b>target's request page</b>: what the switch tells it (open, close, toggle, lock, unlock: the choices depend on
the target's kind). A Multi Switch sets one per target.</li>
<li><kbd>P</kbd>: the switch's properties (timer, delays, wait, toggle, security, rest state, what switching off sends).</li></ol>
<p>Chains work too: a switch can target another switch or a Multi Switch, and a Mission Objective can be completed by a switch.</p>

### Virtual objects

<p>Objects with no shape, for switches, messages, objectives and volumes: <b>Create Virtual Object</b> above, below, left, right, in front
of or behind the current object (0.6 m past its side). <b>Destroy Virtual Object</b> removes one.</p>

### A video in your level

<p>The game already plays videos on screens in a level, no code needed: any texture whose name contains <code>FMVs</code> becomes a video
surface, and a <b>Message</b> strategy set to <i>Activate and Display</i> plays <code>FMVs\message&lt;N&gt;.smk</code> on them, where N is the
message's number. A switch targeting that message starts it. Videos must be Smacker (<code>.smk</code>) files; an mp4 can be converted
with RAD's Video Tools. Video screen objects are an object type in Object Placement.</p>
<details><summary><span>Every menu item and its state</span> <span><b>35</b> work · of 35</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Module flags</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Stability flags</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Find Object</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Find Errors</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Reset fan wind speed</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Help</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Object selection</td><td><span>Works</span></td></tr><tr><td></td><td>Save</td><td><span>Works</span></td></tr><tr><td></td><td>Copy Strategy</td><td><span>Works</span></td></tr><tr><td></td><td>Edit Strategy</td><td><span>Works</span></td></tr><tr><td></td><td>Assign Strategy</td><td><span>Works</span></td></tr><tr><td></td><td>Delete Strategy</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Here</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Above</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Below</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Left</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Right</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Front</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Behind</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Destroy Virtual Object</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Delete Multiple Strategies</td><td><span>Works</span></td></tr><tr><td>Add Flag</td><td>Airduct</td><td><span>Works</span></td></tr><tr><td>Add Flag</td><td>Stair</td><td><span>Works</span></td></tr><tr><td>Add Flag</td><td>Sky Visible</td><td><span>Works</span></td></tr><tr><td>Add Flag</td><td>Fogged</td><td><span>Works</span></td></tr><tr><td>Remove Flag</td><td>Airduct</td><td><span>Works</span></td></tr><tr><td>Remove Flag</td><td>Stair</td><td><span>Works</span></td></tr><tr><td>Remove Flag</td><td>Sky Visible</td><td><span>Works</span></td></tr><tr><td>Remove Flag</td><td>Fogged</td><td><span>Works</span></td></tr><tr><td>View Flag</td><td>Airduct</td><td><span>Works</span></td></tr><tr><td>View Flag</td><td>Stair</td><td><span>Works</span></td></tr><tr><td>View Flag</td><td>Sky Visible</td><td><span>Works</span></td></tr><tr><td>View Flag</td><td>Fogged</td><td><span>Works</span></td></tr><tr><td>View Flag</td><td>Stop Flag View</td><td><span>Works</span></td></tr></tbody></table></div></details>
