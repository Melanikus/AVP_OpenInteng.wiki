# Hierarchy (animation)

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe), build fdd56224. Behaviour is traced from inteng's own code.

<p>Watching and editing a model's skeleton and animations: HUD weapons, aliens, marines, predators.</p>

### The words

<div><table><thead><tr><th>Word</th><th>What it is</th></tr></thead><tbody><tr><td>Hierarchy</td><td>One animated model inside a file: a tree of <b>sections</b> (barrel, hand, magazine...). A HUD file holds several (MelPyth_MarHUD has 8 weapons).</td></tr><tr><td>Section</td><td>One part of the model, with its own shape and its place in the tree. Click one to select it.</td></tr><tr><td>Sequence</td><td>One animation (MarineHUD_Standard_Reload, ..._Fire, ..._Stationary), with key frames and a time.</td></tr><tr><td>Main sequence</td><td>The one being shown and played. P / O play and stop it.</td></tr><tr><td>Delta</td><td>A sequence played ON TOP of the main one, relative to a reference frame (first, middle or current): recoil on top of standing still.</td></tr><tr><td>Key frame flag</td><td>A <b>message from the animation to the game's code</b>: a mark 0-9 on a key frame, read when playback crosses it. The game uses them for the frame a melee hit lands (alien claws, the predator's wristblade), the alien tail, and reload frames. A new flag and one line of game code give a sound, flash or effect at exactly that frame.</td></tr><tr><td>Frame sound</td><td>A sound played when a sequence reaches a key frame.</td></tr><tr><td>Shape set / collection</td><td>Alternate shapes for some sections (another helmet, armour...); a collection groups shape sets.</td></tr><tr><td>Detail level</td><td>Lower-polygon versions of the sections, picked by distance in the game.</td></tr></tbody></table></div>

### 1. Opening a model

<ol><li>Open the HUD or model file itself (<code>MelPyth_MarHUD.RIF</code>, <code>marwep.rif</code>, <code>pred_hud.RIF</code>...).</li>
<li><b>Mode, Hierarchy</b>, then <b>Select Hierarchy</b> (<kbd>H</kbd>): the hierarchies inside the file. Click one: the view switches to that
model alone.</li>
<li><b>Select Sequence</b> opens by itself (<kbd>S</kbd> brings it back). The sequence stands at its start until you press <kbd>P</kbd>.
Closed with Escape, the parts stand piled at the centre, unturned.</li></ol>

<img src="images/hierpile.png" alt="A hierarchy chosen, no sequence yet" width="1008">

The Shotgun chosen, Select Sequence closed with Escape: the parts piled at the centre.
<ol><li value="1">Until a sequence is chosen, the parts stand piled at the centre, unturned, exactly as inteng shows them.</li></ol>

### 2. The screen

<img src="images/hierarchy.png" alt="Hierarchy mode: MelPyth_MarHUD's shotgun, chosen and playing alone" width="1008">

The Shotgun with MarineHUD_Standard_Reload chosen.
<ol><li value="1">inteng's own lines, top left: poly count, detail level, the camera's distance, the sequence, its sound, key frame, timer and time.</li><li value="2">Only the chosen hierarchy is drawn: the level's other objects are hidden while you are in Hierarchy, as inteng does.</li></ol>

<p>inteng's lines top left, each when it applies: the selected section, poly count, camera root, detail level and distances, the shape set,
the sequence and its flags and sounds, key frame, timer and time, the turret and each delta. A <b>left click on a part selects that
section</b>, by its polygons under the pointer.</p>

### 3. Playing

<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>P / O</kbd></td><td>Play / stop the main sequence (all of them with Y on)</td></tr><tr><td><kbd>Y</kbd></td><td>Play commands affect all sequences (the turret and deltas too)</td></tr><tr><td><kbd>D / F</kbd></td><td>Previous / next sequence</td></tr><tr><td><kbd>N / M</kbd></td><td>Previous / next key frame</td></tr><tr><td><kbd>, / . (held)</kbd></td><td>Scrub a stopped sequence (a whole one in about 4 s)</td></tr><tr><td><kbd>- / +</kbd></td><td>The sequence's time down / up by 0.1 s</td></tr><tr><td><kbd>R</kbd></td><td>Every sequence back to its start</td></tr></tbody></table></div>

### 4. Deltas and the turret

<img src="images/hierplay.png" alt="A delta on top of a standing sequence" width="1008">

MarineHUD_Stationary standing, MarineHUD_Standard_Fire as a delta on top.
<ol><li value="1">The main sequence (MarineHUD_Stationary), standing at timer 0.</li><li value="2">The delta's own timer and time: Shift+P played it, Shift+O stopped it.</li><li value="3">The delta (MarineHUD_Standard_Fire, flagged &quot;relative to middle frame&quot;) swings the gun on top of the main pose.</li></ol>

<ol><li>Choose the delta's sequence, right click, <b>Flag delta</b> (relative to the first, middle or current frame).</li>
<li>Back on the main sequence, <b>Add delta</b> (<kbd>Shift+S</kbd>) and pick it: it plays on top of the main pose.</li>
<li><kbd>Shift+P</kbd> / <kbd>Shift+O</kbd> play / stop the delta; <kbd>Shift+-</kbd> / <kbd>Shift++</kbd> its time; <kbd>Shift+,</kbd> /
<kbd>Shift+.</kbd> scrub it. <b>Remove delta</b> takes it off.</li>
<li>The turret (models with a turret section): <kbd>Shift+T</kbd> adds a turret delta, <kbd>K</kbd> / <kbd>L</kbd> turn it 10 degrees.</li></ol>

### 5. Key frame flags and sounds

<ul><li><kbd>0</kbd>-<kbd>9</kbd> put / take a flag on the key frame now; <kbd>Shift+0</kbd>-<kbd>9</kbd> on the delta.</li>
<li><b>Sound, New sound</b>, <b>Edit sound</b>, <b>Delete sound</b>, <b>Apply frame sound</b> (<kbd>Q</kbd>), <b>Clear frame sound</b>
(<kbd>Shift+Q</kbd>); a right click on a sound in the list plays it.</li></ul>

### 6. Shape sets and collections

<p><b>Shape Sets, Select Single Set</b>: the model wears the set you pick. <b>Create / Rename / Select / Delete Collection</b>, <b>Add to /
Remove from Collection</b>, <b>Set Properties</b> (with its Female box), <b>Collection Voice Index</b>.</p>

### 7. Changing the model

<ul><li><b>Copy Hierarchy</b>, <b>Change object for section</b>, <b>Attach shape to bones</b>, <b>Calculate Bounding Box</b>.</li>
<li><kbd>V</kbd> vertex selection, <kbd>Shift+V</kbd> adds the selected vertices to the selected bone.</li>
<li><kbd>Ctrl+R</kbd>: turn the root half round. <kbd>Ctrl+F</kbd>: put each sequence's lowest point on the floor. <span>next build</span></li>
<li><b>Platform</b>: Toggle, Set speed, Set angle.</li></ul>

### 8. The view

<p><b>View mode, Alien / Marine</b>; <kbd>U</kbd> / <kbd>I</kbd> detail level, <kbd>Shift+D</kbd> its distance; <b>Adaptive Degradation</b>;
<b>Dummy Objects</b> and their size; <kbd>T</kbd> text, <kbd>W</kbd> wireframe, <kbd>B</kbd> bones; <kbd>C</kbd> camera root (HUD
weapons from the player's eye); <b>Help</b>.</p>

### 9. Saving

<p><kbd>Return</kbd> saves a changed model, and <b>Mode, Exit</b> saves it without asking, as inteng. With <b>Save changes to sequence times</b>
ticked, time changes are written too. The collections text file is written beside it, named after the model (inteng named it ".txt").</p>

### Still to come

<p>Picking vertices exactly as inteng (the nearest point and any points on top of it), the bone point offsets after <i>Attach shape to
bones</i> and <kbd>Shift+V</kbd> (written as zeros today), the platform floor, and the "Variant N of" line.</p>
<details><summary><span>Every menu item and its state</span> <span><b>58</b> work · of 58</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Exit</td><td><span>Works</span></td></tr><tr><td>View mode</td><td>Adaptive Degradation</td><td><span>Works</span></td></tr><tr><td>View mode</td><td>Dummy Objects</td><td><span>Works</span></td></tr><tr><td>View mode</td><td>Dummy Object Size</td><td><span>Works</span></td></tr><tr><td>View mode</td><td>Marine</td><td><span>Works</span></td></tr><tr><td>View mode</td><td>Alien</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Calculate Bounding Box</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Save changes to sequence times</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Copy Hierarchy</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Change object for section</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Attach shape to bones</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>New sound</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Edit sound</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Delete sound</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Apply frame sound</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Clear frame sound</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Copy between hierarchies</td><td><span>Works</span></td></tr><tr><td>Platform</td><td>Toggle on/off</td><td><span>Works</span></td></tr><tr><td>Platform</td><td>Set speed</td><td><span>Works</span></td></tr><tr><td>Platform</td><td>Set angle</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Select Single Set</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Set Properties</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Select Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Collection Voice Index</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Create Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Delete Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Add to Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Remove from Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Rename Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Help</td><td><span>Works</span></td></tr><tr><td></td><td>Select Hierarchy</td><td><span>Works</span></td></tr><tr><td></td><td>Select Sequence</td><td><span>Works</span></td></tr><tr><td></td><td>Add delta</td><td><span>Works</span></td></tr><tr><td></td><td>Remove delta</td><td><span>Works</span></td></tr><tr><td>Flag delta</td><td>Not a delta sequence</td><td><span>Works</span></td></tr><tr><td>Flag delta</td><td>Deltas relative to first frame</td><td><span>Works</span></td></tr><tr><td>Flag delta</td><td>Deltas relative to middle frame</td><td><span>Works</span></td></tr><tr><td>Flag delta</td><td>Deltas relative to current frame</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>0</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>1</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>2</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>3</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>4</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>5</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>6</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>7</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>8</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>9</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>0</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>1</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>2</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>3</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>4</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>5</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>6</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>7</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>8</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>9</td><td><span>Works</span></td></tr></tbody></table></div></details>
