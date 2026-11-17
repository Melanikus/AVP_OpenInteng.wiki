# Object Placement

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe), build fdd56224. Behaviour is traced from inteng's own code.

<p>Placing and editing objects: weapons and pickups, switches, NPCs, generators, sounds, particles, the player's start, placed models.</p>

### Placing

<ul><li>Every <b>Create</b> asks <i>Name Object</i> first. Ready-made lists make weapons, ammo, lights and pickups at the view.</li>
<li><b>Create, With shape</b>: the <b>Shape Chooser</b> lists the level's shapes; <kbd>Return</kbd> takes one, <kbd>Esc</kbd> leaves.</li>
<li><b>Create AVP generator, Bad Guy, Player start, Sound, Particle Generator, Light (Bulb / Simple / Mine)</b>: made at the view.</li>
<li><b>Find</b> is inteng's Select Object list; <b>Duplicate</b> as inteng; <b>Delete</b>.</li></ul>

### Moving

<p><kbd>F</kbd> flies the selected object with the camera (<kbd>F</kbd> again drops it); <b>Gravity</b> drops it to the floor;
<b>Rescale</b>, <b>Replace shape</b>, <b>Move rel. to poly</b>; the split views show it from three sides.</p>

### Editing: inteng's own windows

<img src="images/gensettings.png" alt="Object Placement: a generator's Edit, inteng's Generator Settings" width="1008">

A generator's Edit: inteng's Generator Settings window.
<ol><li value="1">Who it makes: the marine, civilian and alien weightings.</li><li value="2">How fast: the global times, or the generator's own rates and Max NPCs.</li><li value="3">When and where: Multiplayer start and modes, and the difficulty levels it appears on.</li></ol>

<ul><li><b>Generator Settings</b>: who it makes (weightings), how fast (global times or its own rates, Max NPCs), multiplayer and difficulty.</li>
<li><b>Sound Edit</b>: the sound from the game's own sound list (Play to hear it), its inner and outer range, volume and flags. Placed sounds
play in the view: each starts when made or edited, and stops beyond its outer range.</li>
<li><b>Edit object properties</b> for an enemy (its type and that type's own fields) and <b>Particle generator properties</b>
<span>next build</span>.</li>
<li>A simple object's type includes <b>Video Screen</b> (see Strategy, <a href="Strategy">A video in your level</a>).</li></ul>

### Alternate locations and tracks

<p><b>Alternate locations</b>: Add new, Delete Current, Assign Group Number, Next, Prev, Change shown location. <b>Edit Track</b> opens
Track Editing; <b>Copy / Paste Track</b>.</p>
<details><summary><span>Every menu item and its state</span> <span><b>56</b> work · <b>2</b> not built yet · 3 did nothing in inteng · of 61</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Exit</td><td><span>Not built yet</span></td></tr><tr><td>Mode</td><td>Save</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Acoustic Mode</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Find</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Delete</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Edit</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Rescale</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Move relative</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Replace shape</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Edit Track</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Copy Track</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Paste Track Relative</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Paste Track Absolute</td><td><span>Works</span></td></tr><tr><td>Create</td><td>With shape</td><td><span>Not built yet</span></td></tr><tr><td>Create</td><td>Choose</td><td><span>Works</span></td></tr><tr><td>Create</td><td>Selected</td><td><span>Works</span></td></tr><tr><td>Create</td><td>AVP generator</td><td><span>Works</span></td></tr><tr><td>Create</td><td>AVP Bad Guy</td><td><span>Works</span></td></tr><tr><td>Create</td><td>Player starting position</td><td><span>Works</span></td></tr><tr><td>Create</td><td>Sound</td><td><span>Works</span></td></tr><tr><td>Create</td><td>Particle Generator</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Add new</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Delete Current</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Assign Group Number</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Next</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Prev</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Change shown location (all objects)</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Keys</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Move rel. to poly</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Snap To Vertex</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Lighting</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Toggle Split Screen</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Toggle Gravity</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Show Polygon Counts</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit without shape</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit with shape</td><td><span>Works</span></td></tr><tr><td>Show</td><td>All Shapes</td><td><span>Did nothing in inteng either</span></td></tr><tr><td>Show</td><td>Sprites</td><td><span>Did nothing in inteng either</span></td></tr><tr><td>Show</td><td>Dynamic Objects</td><td><span>Did nothing in inteng either</span></td></tr><tr><td>Create Weapon</td><td>Pulse Rifle</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Smartgun</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Flame Thrower</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Sadar</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Grenade Launcher</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Minigun</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Pistol</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Skeeter</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Pulse Rifle</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Pulse Rifle Grenade</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Smartgun</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Flame Thrower</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Sadar</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Grenade Launcher</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Minigun</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Speargun</td><td><span>Works</span></td></tr><tr><td>Create Light</td><td>Bulb</td><td><span>Works</span></td></tr><tr><td>Create Light</td><td>Simple</td><td><span>Works</span></td></tr><tr><td>Create Light</td><td>Mine</td><td><span>Works</span></td></tr><tr><td>Create Other</td><td>Armour (small)</td><td><span>Works</span></td></tr><tr><td>Create Other</td><td>Stimpack</td><td><span>Works</span></td></tr><tr><td>Create Other</td><td>Predator Field Charge</td><td><span>Works</span></td></tr></tbody></table></div></details>
