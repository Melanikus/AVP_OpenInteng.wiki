# AVP_OpenInteng manual

AVP_OpenInteng is an open-source level editor for Aliens versus Predator (Classic 2000) that recreates Rebellion's inteng, screen by screen. Maps made with it play in the Steam game and in AvPx.

**New:** see [What's new](Whats-new) for the newest builds.


## Contents

1. [Install & Basics](#install--basics)
2. [Quick start](#quick-start)
3. [The screen](#the-screen)
4. [Moving around and drawing](#moving-around-and-drawing)
5. [Construction (the hub)](#construction-the-hub)
6. [Module Linking (Reviewed)](#module-linking)
7. [Adjacent Modules](#adjacent-modules)
8. [Path](#path)
9. [Waypoint](#waypoint)
10. [Strategy](#strategy)
11. [Object Placement](#object-placement)
12. [Light Sourcing](#light-sourcing)
13. [Hierarchy (animation)](#hierarchy-animation)
14. [Texture Map](#texture-map)
15. [Track Editing](#track-editing)
16. [Shape Mode (Reviewed)](#shape-mode)
17. [Video](#video)
18. [Sky Map (AvPx)](#sky-map)
19. [Differences from inteng](#differences-from-inteng)

---

## Install & Basics

<p>AVP_OpenInteng is a level editor for <b>Aliens versus Predator</b> (Classic 2000). It does what Rebellion's own editor,
<i>inteng</i>, did, screen by screen. The rooms themselves are made in Blender with the BlendRIF plugin; everything else is done here.</p>

<ul><li><b>Install.</b> With Aliens versus Predator Classic installed, put <code>AVP_OpenInteng.exe</code>, its DLLs and
<code>AVP_OpenInteng.ini</code> in the game's <code>Tools</code> folder, beside inteng (<code>inteng.exe</code>, <code>font16.fnt</code>,
<code>font8.fnt</code>). The editor reads inteng's icons, names and fonts from those files; without them it still works, with plain boxes,
and says so.</li>
<li><b>Open a level.</b> Double-click a <code>.rif</code>, drag it onto the exe, or right-click it and <b>Open with</b>. Started with no
file, the editor says <i>"Please load a rif file by double clicking on it"</i> and quits, as inteng did.</li>
<li><b>Save.</b> Saving writes the level you opened, in its own place, so the game sees your changes at once. The level as it was when you
opened it is kept beside it as <code>.rif.bak</code>. The hub's <b>File</b> menu holds <b>Save</b>; like inteng, the editor also saves
by itself when you leave a screen after a change. Sky Map, and closing the window, ask <b>Save changes?</b> first.</li>
<li><b>Window size.</b> It opens at the size in inteng's <code>IntengOptions.ini</code>, kept within your monitor.
<code>-r1280x720</code> and <code>-w</code> (a normal window) work as inteng's did.</li></ul>

[Back to the contents](#contents)

---

## Quick start

<p>For a brand new map, built in Blender and opened here:</p>

<ol><li><b>Module Linking is your first stop.</b> A <b>module</b> is a room, or one piece of a big room: the box of space you are
standing in. The game never draws the whole level: it draws the module you stand in and the modules <b>linked</b> to it. So every
module needs a link to each module that can be seen from inside it. A missing link is a room that pops in or vanishes as you walk;
too many links and the game draws rooms nobody can see. <b>AutoLink</b>, <b>Environment</b> looks out of every doorway of every module
and makes the links for the whole map; you wait until it ends (<a href="#module-linking">Module Linking</a>). Module Linking goes
along with the screens that say where creatures can go, <a href="#adjacent-modules">Adjacent Modules</a>, <a href="#waypoint">Waypoint</a>
and <a href="#path">Path</a>: leave it with <b>Mode</b>, <b>Exit + New Adjacencies</b> and each module's neighbours, the modules that
touch it, are worked out from its links.</li>
<li><b>Textures and lighting are your next stop: how the map looks.</b> <a href="#texture-map">Texture Map</a> puts pictures on the
polygons, and <a href="#light-sourcing">Light Sourcing</a> places the lights and saves their light into the level. The sky: in the stock
game a room shows the sky when it has the <b>Sky Visible</b> flag, set in <a href="#strategy">Strategy</a>; in AvPx the level has a sky of
its own, made in <a href="#sky-map">Sky Map</a>.</li>
<li><b>Then what is in the map and what it does.</b> <a href="#object-placement">Object Placement</a> puts things in the level and
<a href="#strategy">Strategy</a> gives them their behaviour; <a href="#track-editing">Track Editing</a> moves lifts and platforms.</li></ol>

#### The screens, by what the game does with them

<p>A level is cut into <b>modules</b>: box-shaped rooms, and pieces of rooms, that never overlap. Screens on the same row
are used together, usually in the order given.</p>

<table>
<tr><th>Purpose</th><th>Mode</th><th>Description</th></tr>
<tr><td><b>Room visibility</b></td>
<td><a href="#module-linking">Module Linking</a></td>
<td>Standing in a module (a room), the game draws only the modules <b>linked</b> to it; the rooms behind a door are drawn while the door is open.
The same links decide which creatures are in the player's sight, which changes how they move (near and far, in the next row).</td></tr>
<tr><td><b>NPC pathfinding</b></td>
<td><a href="#module-linking">Module Linking</a> (leave it with <b>Mode</b>, <b>Exit + New Adjacencies</b>), then
<a href="#adjacent-modules">Adjacent Modules</a>, <a href="#waypoint">Waypoint</a>, <a href="#path">Path</a></td>
<td><b>Near</b> is a creature in a module the game is drawing from where you stand (Module Linking decides that). It really walks,
steered every frame. What steers it:
<ul><li><b>Aliens:</b> the room's <b>waypoints</b> (<a href="#waypoint">Waypoint</a>): boxes joined by links, over walls and ceilings as
well as the floor. Alien links are theirs alone. In a room with no waypoints an alien heads straight for its prey.</li>
<li><b>Marines and predators:</b> the same waypoints, plain links only. On patrol they make for the next module of their <b>path</b>
(<a href="#path">Path</a>), which their strategy names.</li></ul>
<b>Far</b> is a creature anywhere else: across the map, or in a room that is not drawn from where you stand. The game does not walk it.
On a timer it moves the creature on by one module. What decides where:
<ul><li><b>Every creature:</b> it can only go into a module on its module's <b>adjacent</b> list, and is set down at that pair's
<b>entry point</b> (<a href="#adjacent-modules">Adjacent Modules</a>; the lists are made by Module Linking's Exit + New Adjacencies, and
the entry points show as orange cubes on the Waypoint screen).</li>
<li><b>Aliens:</b> they take the neighbour where the player's scent is stronger.</li>
<li><b>Marines and predators on patrol:</b> they take the next module of their path.</li></ul></td></tr>
<tr><td><b>Object placement and behaviour</b></td>
<td><a href="#object-placement">Object Placement</a>, <a href="#strategy">Strategy</a>, <a href="#track-editing">Track Editing</a>,
<a href="#path">Path</a>, <a href="#video">Video</a></td>
<td>Object Placement puts a thing in the level: a switch, a weapon, an enemy, a generator, a sound, the player's start. Strategy gives it
its behaviour and names what it acts on (a switch opens a door, a generator makes enemies, a message plays). A lift or a platform moves
along the track made in Track Editing, a marine on patrol follows the path its strategy names, and a message can play a film made in Video.</td></tr>
<tr><td><b>Textures, lighting and sky</b></td>
<td><a href="#texture-map">Texture Map</a>, <a href="#light-sourcing">Light Sourcing</a>, <a href="#sky-map">Sky Map</a>,
<a href="#hierarchy-animation">Hierarchy</a>, <a href="#shape-mode">Shape Mode</a></td>
<td>Texture Map puts pictures on polygons. Light Sourcing works out the light kept at every corner of every polygon: save it again after
rooms or lights change. Sky Map is the level's sky in AvPx. Hierarchy shows a model's skeleton and animations. Shape Mode is how an object
breaks into pieces.</td></tr>
<tr><td><b>Start and switch</b></td>
<td><a href="#construction-the-hub">Construction</a></td>
<td>The mode you start in and switch back to between all the other modes. It holds the selection of modules and of placeable objects,
and the functions only Open Inteng has, such as <b>Save</b> and <b>Export map</b>.</td></tr>
</table>

> ### Open Inteng works for both games: the Steam game and AvPx
>
> **Open Inteng was made to replace the original inteng, and it also supports the extras of AvPx ([Melanikus/AvP](https://github.com/Melanikus/AvP)).**
> A map saved here works in both games, and it is **the same file**. The Steam game plays it as any map; AvPx plays it with the extras.
>
> Everything AvPx adds is written into one section of the level file, a chunk named **`AVPXDATA`**, which the Steam game does not read.
> Inside it each extra has its own record: `AVPXSYST`, `AVPXSUNS` and `AVPXSHIP` (the sky made in Sky Map: its star system, the level's
> sun, the ships), `AVPXWATR`, `AVPXFALL` and `AVPXRAIN` (water, waterfalls, rain), `AVPXPRNT` (an object that follows another: Set Parent)
> and `AVPXRIDE` (a moving object that carries what stands on it).

[Back to the contents](#contents)

---

## The screen

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe). Behaviour is traced from inteng's own code.

<img src="images/hub.png" alt="Construction, the hub: a selected object in orange, inteng's own lines top left" width="1008">

The hub on a level: inteng's lines top left, a selected object orange, the bar hidden.
<ol><li value="1">inteng's lines: Frame Rate, Speed, View Distance and Polygon count. The menu bar is hidden until the pointer touches the top edge or Ctrl is held.</li><li value="2">The selected object, drawn orange as inteng draws a selection on the hub.</li><li value="3">Only what lies within the view distance is drawn (H / N change it).</li></ol>

<p>The editor looks like inteng: a black view, inteng's white lines of text top left, and inteng's menus. Everything is drawn in
<b>inteng's own font</b> (<code>font16.fnt</code>), crisp, one pixel per dot.</p>

#### The menu bar

<ul><li>Hidden until the pointer touches the <b>top edge</b> of the screen, or <kbd>Ctrl</kbd> is held; it stays while the pointer is on it.</li>
<li>Blue, with white words; the item under the pointer is <b>orange</b>; an item that is "on" is <b>yellow</b>; the access letter is underlined.
A row with a triangle opens a <b>sub-menu</b> (for example <b>Mode, Strategy Data</b>: Normal / No Textures).</li>
<li>Click a title to open it. Once one is open, moving onto another title opens that one.</li>
<li>Menus and dialogs are drawn over everything; while a menu is up, inteng's lines aren't drawn.</li>
<li>Screens inteng built in code (Strategy, Path, Waypoint, Hierarchy, Texture Map, Track Editing) have a menu bar of their own, as inteng had; a row too long for the window wraps onto another row. A <b>right click</b> in the view opens the screen's own pop-up menu at the pointer, and on some screens that pop-up holds the rest of the rows: Waypoint's bar holds <b>Mode</b>, <b>Entry points</b>, <b>Help</b> and <b>Alien auto waypoint</b>, and its other rows are in the pop-up; Texture Map shows one bar (<b>Mode</b>, <b>Options</b>, <b>Misc</b>, <b>Anim</b>, <b>Copy Texturing</b>, <b>Selection</b>, <b>Import</b>, <b>AvPx Sky Map</b>).</li></ul>

#### Dialogs and messages

<p>inteng's own windows: black, white frame, red title band, blue buttons. Its questions, lists, number boxes and message boxes appear
where inteng showed them, with its words. <kbd>Return</kbd> and <kbd>Esc</kbd> behave as in inteng.</p>

#### Help

<p>Each screen's <b>Help</b> shows inteng's own help pages, laid out as inteng did; click to go on. Nothing else is drawn over them.</p>

#### What's ours

<p>Two small things inteng didn't have: the line at the <b>bottom left</b> saying what the last command did, and the <b>field panel</b> (top
right) showing the fields of whatever is selected.</p>

#### Taking a screenshot that remembers where you were

<p>For: a picture of your map to share, or to show a problem: the picture itself says where you were and what you were doing.</p>
<ol><li><kbd>Print Screen</kbd>, or <kbd>Shift</kbd>+<kbd>F12</kbd> when Windows keeps Print Screen for its own capture.</li>
<li>The status line says <i>Screenshot saved</i>. The picture is in <code>Documents\AVP_OpenInteng\shots</code>, named
<code>&lt;map&gt;-&lt;date&gt;-&lt;time&gt;.png</code>.</li></ol>
<ul><li>The frame is saved as shown, menus and windows included. The key changes nothing: an open menu or question stays as it was.</li>
<li>Inside the picture: the map's name, the screen you are in, the camera's place (in metres) and turn, the current module, what is selected
or picked (modules, objects, a light, a strategy, a hierarchy and sequence), the status line and the log's last lines.</li>
<li>No folders and no user names go into it, so it is safe to send.</li>
<li>Differences from inteng: inteng has no such key.</li></ul>

[Back to the contents](#contents)

---

## Moving around and drawing

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe). Behaviour is traced from inteng's own code.

<p>inteng's own keys. <b>Help, Keys</b> lists them on every screen.</p>
<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>A / Z</kbd></td><td>Forward / back, a step at a time</td></tr><tr><td><kbd>Shift+A</kbd></td><td>Speed up the longer you hold it; let go and you keep gliding</td></tr><tr><td><kbd>Shift+Z</kbd></td><td>Slow down</td></tr><tr><td><kbd>Space</kbd></td><td>Stop gliding</td></tr><tr><td><kbd>C (held)</kbd></td><td>Freeze the camera</td></tr><tr><td><kbd>Arrows</kbd></td><td>Move sideways and up / down</td></tr><tr><td><kbd>Numpad</kbd></td><td>Turn and look</td></tr><tr><td><kbd>] / [</kbd></td><td>Speed up / slow down (kept between sessions)</td></tr><tr><td><kbd>F1 - F10</kbd></td><td>Jump to a saved camera</td></tr><tr><td><kbd>Shift+F1 - F10</kbd></td><td>Save the camera there ("Camera position saved")</td></tr></tbody></table></div>
<p>Any plain move key stops a glide. The view is drawn at most 25 times a second, as inteng.</p>

#### View distance

<p>Like inteng, the hub and Module Linking draw only what lies within the <b>view distance</b>: one setting for every screen, kept
between sessions. On the hub <kbd>H</kbd> / <kbd>N</kbd> change it; in Module Linking and Adjacent Modules <kbd>J</kbd> / <kbd>M</kbd>.
The starting value, 2 on the counter, is 10 metres.</p>

#### Drawing

<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>7</kbd></td><td>Filled</td></tr><tr><td><kbd>8</kbd></td><td>Polyline: every polygon as lines</td></tr><tr><td><kbd>9</kbd></td><td>Filled polyline</td></tr><tr><td><kbd>0</kbd></td><td>Mixed (in Module Linking only)</td></tr><tr><td><kbd>B</kbd></td><td>Gouraud shading on / off</td></tr><tr><td><kbd>Ctrl+B</kbd></td><td>Headlight: a light on the camera</td></tr></tbody></table></div>

[Back to the contents](#contents)

---

## Construction (the hub)

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe). Behaviour is traced from inteng's own code.

<p>The first screen: from here <b>Mode</b> goes to every other screen, and each screen's <b>Exit</b> comes back here.</p>
<ul><li>A click selects a module or object: it turns <b>orange</b>, with its name and data in inteng's lines.</li>
<li><b>File</b>: Quit, Save (ours), Write Asc File (and Doors closed).</li>
<li><b>Mode</b>: Texture Map, Module Linking, Adjacent Modules, Light Sourcing, Object Placement, Waypoint, Path, Hierarchy, Strategy Data
(a sub-menu: Normal / No Textures).</li>
<li><b>Object</b>: Find Object, Find Small Modules, Set Base Module, Change Object Type. <b>Shape</b>: move the centre, Recalculate
Normals and Extents, Merge Objects, Delete Module's Data. <b>Miscellaneous</b>: polygon tools (Merge, Split, Unmerge, Module Overlaps,
Non-Planar Quads). <b>Options</b>: Select by polygons, Prefer .BMP, Use Polygon View Distance.</li>
<li>Nothing you selected in another mode stays selected here, as inteng.</li></ul>
<details><summary><span>Every menu item and its state</span> <span><b>31</b> work · <b>4</b> not built yet · of 35</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>File</td><td>Quit</td><td><span>Works</span></td></tr><tr><td>File</td><td>Write C File</td><td><span>Not built yet</span></td></tr><tr><td>File</td><td>Write Asc File</td><td><span>Works</span></td></tr><tr><td>File</td><td>Write Asc File (Doors closed)</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Texture Map</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Module Linking</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Adjacent Modules</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Light Sourcing</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Object Placement</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Waypoint</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Path</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Hierarchy</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Strategy Data</td><td><span>Not built yet</span></td></tr><tr><td>Mode</td><td>Normal</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>No Textures</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Find Object</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Find Small Modules</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Set Base Module</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Change Object Type</td><td><span>Not built yet</span></td></tr><tr><td>Object</td><td>Module</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Placed</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Delete Module's Data</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Merge Objects</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Fix tears between Objects (Selected)</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Fix tears between Objects (All)</td><td><span>Works</span></td></tr><tr><td>Shape</td><td>Recentre Shape</td><td><span>Not built yet</span></td></tr><tr><td>Shape</td><td>Move centre to top</td><td><span>Works</span></td></tr><tr><td>Shape</td><td>Move centre to bottom</td><td><span>Works</span></td></tr><tr><td>Miscellaneous</td><td>Keys - Movement</td><td><span>Works</span></td></tr><tr><td>Miscellaneous</td><td>Keys - Mode</td><td><span>Works</span></td></tr><tr><td>Miscellaneous</td><td>Module Overlaps</td><td><span>Works</span></td></tr><tr><td>Miscellaneous</td><td>Recalculate Normals and Extents</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Select by polygons</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Prefer .BMP over .RIM</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Use Polygon View Distance</td><td><span>Works</span></td></tr></tbody></table></div></details>

[Back to the contents](#contents)

---

## Module Linking

### A new map

**AutoLink > Environment**, then wait. AutoLink goes through every room, and the coloured pictures run in the corner; the level is linked only when they stop. That's all a new map needs.

For this example the level's links were emptied first, so it starts as a new map does: **AutoLink > Delete Links > Environment**. It asks before it deletes.

<img src="images/ml-reset-menu.png" alt="Module Linking: AutoLink > Delete Links > Environment lit in the AutoLink menu" width="1008">

AutoLink > Delete Links > Environment, lit.

<img src="images/ml-reset.png" alt="Module Linking: after Delete Links > Environment, every module white and the count at the foot of the screen" width="1008">

After Delete Links > Environment: no module has a link left (294 modules here), and the foot of the screen says so. This example ran on a copy of the level, which the foot names.

<img src="images/ml-autolink-env-menu-v3.png" alt="Module Linking: AutoLink > Environment lit in the AutoLink menu" width="1008">

AutoLink > Environment, lit in the AutoLink menu.

![AutoLink at work: its pictures run live in the corner](images/ml-autolink-environment-v3.gif)

① the picture counter ② right-click cancels ③ AutoLink's pictures, live: each colour is one room it can see. **Wait until the pictures stop.**

### A new module on an already linked map

Pick the new module, **AutoLink > Module**, then **AutoLink > Add Reverse Links > Module**. The first links the new room to every room it can see; the second links those rooms back to it. While AutoLink runs you can keep moving the view, and **right-click** cancels it. When it ends, every module it saw is linked, doors and their branches included.

<img src="images/ml-autolink-module-menu.png" alt="Module Linking: the new room picked, AutoLink > Module lit" width="1008">

The new room picked (purple), with AutoLink > Module lit.

<img src="images/ml-autolink-module.gif" alt="Module Linking: AutoLink > Module on the emptied map, every frame: the row lit, AutoLink's pictures in the corner, then the rooms it can see yellow and the doors red" width="1008">

AutoLink > Module on the emptied map, every frame: the row lit, AutoLink's pictures in the corner, then the rooms it can see in yellow and the doors in red. For one module AutoLink takes two frames here; the animation holds them so you can see them. Every link is new on the emptied map, so the foot counts 16; on the map as it was (the next picture) it adds 13.

<img src="images/ml-autolink-module.png" alt="Module Linking: after AutoLink > Module, the rooms it can see are yellow and a door it can see is red" width="1008">

After AutoLink > Module: the rooms it can see are linked (yellow); a door it can see has its branch closed (red).

<img src="images/ml-reverse-menu.png" alt="Module Linking: AutoLink > Add Reverse Links > Module lit" width="1008">

AutoLink > Add Reverse Links > Module, lit.

<img src="images/ml-reverse.png" alt="Module Linking: after Add Reverse Links > Module" width="1008">

After Add Reverse Links > Module: those rooms are linked back to the new room.


### If you see glitches, linking by hand

If, as you walk the level in the game, rooms pop in or vanish, fix those links by hand. An AvP level is split into **modules**: box-shaped volumes that never overlap. Standing in one, the game draws only the modules **linked** to it. Rooms behind a door are a **branch** of that door, drawn only while it is open. Fox's rule of thumb: keep 1,000 to 1,500 polygons linked in at any one time.

**Reading the colours:**
- **Blue, the base = you:** where your player stands in the game, where you saw the glitch from.
- **Yellow:** the other rooms and pieces of the map that are visible from where your player is standing.
- **Red:** a closed door. Click it and choose **Open Branch** to see, in yellow, what else would show if the door were open.

> **Note: doors with glass or anything see-through.** You have to account for those yourself. The rooms behind such a door can be seen even while it is closed, but AutoLink and branches treat a closed door as a wall. Link those rooms with **Normal Link** (not into the door's branch), so they are drawn while the door is shut. Which is to say: **Close Branch**, then add the rooms that are visible through the glass as **Normal Link**s.

Here on Genshd1, from a room with no links yet:

**1. Mode > Module Linking.** Everything starts white.

<img src="images/ml-step1-menu.png" alt="Module Linking: Mode > Module Linking lit in the hub's Mode menu" width="1008">

Mode > Module Linking, lit in the Mode menu.

<img src="images/ml-step1.png" alt="Module Linking: the level in Module Linking, everything white" width="1008">

Module Linking: everything starts white.

**2. Set the base (you, the player).** Click a room (it turns purple), right-click > **Set Base** (**S**). It turns **blue**; the foot of the screen names it and counts its links.

<img src="images/ml-step2-menu.png" alt="Module Linking: SHED06 picked (purple), Set Base lit in the right-click menu" width="1008">

The room picked (purple), with Set Base lit in the right-click menu.

<img src="images/ml-step2.png" alt="Module Linking: SHED06 set as the base, blue" width="1008">

SHED06 is the base (you, the player): blue.

**3. Link every room you can see from the base (you, the player).** Click one, right-click > **Normal Link** (**N**). It turns yellow.

<img src="images/ml-step3-menu.png" alt="Module Linking: a room seen from the base, Normal Link lit in the right-click menu" width="1008">

A room seen from the base, with Normal Link lit. Its name shows at the top left.

<img src="images/ml-step3.png" alt="Module Linking: the room linked, yellow" width="1008">

The room is linked: yellow.

**4. A door: Normal Link the door itself**, not Branch Link.

<img src="images/ml-step4-menu.png" alt="Module Linking: the door picked, Normal Link lit in the right-click menu" width="1008">

The door, with Normal Link lit.

<img src="images/ml-step4.png" alt="Module Linking: the door linked, yellow" width="1008">

The door is linked: yellow.

**5. Branch Link (B) on the first room behind the door.** The door turns **green**: it holds a branch, the rooms behind it. While it is green, Normal Link adds the next rooms *into* the branch.

<img src="images/ml-step5-menu.png" alt="Module Linking: the first room behind the door picked, Branch Link lit in the right-click menu" width="1008">

The first room behind the door, with Branch Link lit.

<img src="images/ml-step5.png" alt="Module Linking: the door green, holding its branch, with the branch's room yellow" width="1008">

The door is green: it holds a branch. The branch's room is yellow.

**6. Close Branch (C) on the door when its branch is done.** It turns **red** and its rooms are hidden. Until you close it, every Normal Link keeps going into the branch. **Open Branch (O)** reopens it, to add more rooms to it.

<img src="images/ml-step6-menu.png" alt="Module Linking: the door picked, Close Branch lit in the right-click menu" width="1008">

The door, with Close Branch lit.

<img src="images/ml-step6.png" alt="Module Linking: the door red, its branch closed and its rooms hidden" width="1008">

The door is red: its branch is closed and its rooms are hidden.

**7. Next room:** click it and **Set Base**; the previous base's links are written as you move on. Leaving the mode saves, like inteng (the first save of a sitting keeps your file as `.bak`). **Delete Link (D)** takes a picked room's link off.

**Picking:** **Shift + click** picks several, **Delete + click** takes one off. **Shift + S** follows the camera: the module you stand in becomes the base (you, the player) (**S** stops it). You can click a module from outside it.

**Doors:** only proximity doors, switch doors and lift doors ever open, so branches go on door modules; a branch on anything else stays closed forever. Green and red are only the editing state: in the game, open or closed is the door's own. Links go one way: what the room behind a door can see is set when that room is the base (you, the player) (**Add Reverse Links** copies links back).

**Seeing what you link:** views **7** Filled, **8** Polyline, **9** Filled Polyline, **0** Mixed. **V** draws only the linked rooms. **H** hides the picked room, **U** shows every hidden room, **L** shows the last one hidden. **J / M** change the view distance.

**Colours:** base **blue**, linked **yellow**, a door holding a branch **green** (open) or **red** (closed), picked **purple**, not linked **white**.

### AutoLink, every item

<p>Telling the game which rooms it may draw from where. Checked line by line against inteng, tested on your levels.</p>

- **Module / Environment:** the picked modules / every module, keeping their links and adding what is seen.
- **Module (delete old) / Environment (delete old):** wipe their links first, then rebuild them.
- **Delete Links > Module / Environment:** wipe without linking (Environment asks first).
- **Add Reverse Links > Module / Environment:** for every link A to B, adds B to A.
- **Set Visibility:** a distance in metres beyond which a seen module isn't linked.
- **Load from file:** takes saved views from a `.mlf` beside the level, one picture per view.

How it works: for each module it stands the camera in every doorway to a neighbour and takes pictures (straight through, four turned, two shifted), every module drawn in its own colour; every module seen is linked. A door's rooms are pictured again through the door and go in as that door's branch, closed. inteng's AutoLink worked only on a 16-bit display; ours works on any PC.

### Seeing how much is linked

<p><b>Base, Show All</b> colours every module by how many polygons it has linked in, with the legend until <kbd>Esc</kbd> or a click:
0-1199 green, 1200-1499 blue, 1500-1999 orange, 2000 and up red.</p>

### Keys

<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>Left click</kbd></td><td>Pick the module under the pointer</td></tr><tr><td><kbd>Shift+click / Delete+click</kbd></td><td>Add a pick / take one off</td></tr><tr><td><kbd>S</kbd></td><td>Set the picked module as the base</td></tr><tr><td><kbd>Shift+S</kbd></td><td>Follow the camera (S stops it)</td></tr><tr><td><kbd>N</kbd></td><td>Normal link</td></tr><tr><td><kbd>B</kbd></td><td>Branch link</td></tr><tr><td><kbd>D</kbd></td><td>Delete the link</td></tr><tr><td><kbd>C / O</kbd></td><td>Close / open the branch</td></tr><tr><td><kbd>H / U / L</kbd></td><td>Hide the picked modules / un-hide all / un-hide the last</td></tr><tr><td><kbd>V</kbd></td><td>Only draw linked modules</td></tr><tr><td><kbd>J / M</kbd></td><td>View distance up / down</td></tr><tr><td><kbd>7 / 8 / 9 / 0</kbd></td><td>Filled / polyline / filled polyline / mixed</td></tr><tr><td><kbd>Right click</kbd></td><td>The link menu at the pointer</td></tr></tbody></table></div>
<p>On entry, links that name something that isn't a module are cleaned out and the branches renumbered, as inteng does (only Caverns_A
has any).</p>
[Back to the contents](#contents)

---

## Adjacent Modules

> Written from a test run of this build (Windows, hidden, a copy of Stranded). Every picture of the view is taken from the same kind of place: a camera 45 degrees up and 135 degrees round from the module, near for one module and farther back when a step takes in more of them (the three distances are named in the tour's header: 4 m, 9 m and 11 m). The click that picks a module is made from inside the room. Every menu row is shown lit, then what it does. Everything here is what the editor shows; none of it was played in the game.

<p>Adjacent Modules: which modules each module touches, so the game knows where an alien or a marine can pass from one to the next. The bar across the top has <b>Mode</b>, <b>Link</b>, <b>Base</b>, <b>View Mode</b> and <b>Misc</b>. Colours in the view: the picked module is magenta, the neighbours of the current module are yellow, and <b>Show All</b> paints every module that has a list blue.</p>

#### Near and far: when the game uses these lists

<p>The game moves a creature in one of two ways. Which one depends on Module Linking: a creature in a module the game is drawing (the
room the player stands in, and the modules linked to it) is <b>near</b>; a creature in any other module is <b>far</b>.</p>

<ul><li><b>Near:</b> the creature really moves. It walks, runs or crawls, steered every frame towards its target, by the room's waypoints
where it has them (see <a href="#waypoint">Waypoint</a>).</li>
<li><b>Far:</b> the game does not walk it. On a timer it moves the creature on by one module: into one of the modules on its module's
adjacent list, set down at that pair's entry point when the player can see the place, otherwise at a resting place inside the module.
A hunting alien takes the neighbour where the player's scent is stronger; the scent itself spreads from room to room.</li></ul>

<p>So the lists on this screen are what far creatures move by. A module with no neighbours is one that no far creature can enter or
leave, and a module wrongly on a list is a wall that creatures come through.</p>

#### You do not build these lists by hand

<p>The lists come from <b>Module Linking</b> (see its section): link the level there, leave it with <b>Mode &gt; Exit + New Adjacencies</b>, and every module gets its neighbours, and their entry points, from its links. This screen is for <b>looking</b> at the result and correcting it: <b>Show All</b> and <b>Find Not Done</b> find what is missing, <b>Add</b> and <b>Delete</b> fix a pair the editor got wrong, <b>Set Current</b> writes the change.</p>
<p>An <b>entry point</b> is the place where an alien or a marine passes from a module into its neighbour. Every neighbour on a module's list has one. The editor works them out whenever a list is written (<b>Add</b>, <b>Set Current</b>, Module Linking's two exit rows) and for the whole level with <b>Misc &gt; Recalculate Entry Points</b>. This screen does not draw them: to see them, open the Waypoint screen on an AI module (see the end of this section and the Waypoint section).</p>

#### How Module Linking makes them

<p>For: a level with modules that have no list. <b>Mode &gt; Exit + New Adjacencies</b> in Module Linking.</p>
<ol><li>In Module Linking, the <b>Mode</b> menu has two rows that leave the screen and make the lists: <b>Exit + New Adjacencies</b> and <b>Exit + All Adjacencies</b>.</li></ol>

<img src="images/am-ml-menu.png" alt="Module Linking's Mode menu with Exit + New Adjacencies lit" width="800">

The row, lit.

<ol start="2"><li><b>Exit + New Adjacencies</b> makes a list for each module that has none yet. For every module, and every module it is linked to, whose boxes meet with an opening wide enough, each goes on the other's list. Then every entry point is worked out.</li></ol>

<img src="images/am-ml-new.png" alt="The first screen after the exit: the level as lines, the four text lines top left" width="1008">

After the exit.
<ol><li value="1">The status line says: <b>Adjacent module data for the new modules: 0 modules made (0 entries), 38 had no module data; Entry points calculated: 192 worked out, 27 changed; Saved a copy: Stranded-edited.rif</b>. Stranded's modules that can have a list already had one, so none was made. (<b>Saved a copy</b> is the test run's stand-in for the real save: see <i>Start here, Saving</i>.)</li></ol>

<ol start="3"><li>Open <b>Mode &gt; Adjacent Modules</b>, <b>Base &gt; Show All</b>: every module with a list is blue.</li></ol>

<img src="images/am-showall-new.png" alt="The whole level in blue, a few white lines at the bottom left" width="1008">

<b>Show All</b> after.
<ol><li value="1">The status line: <b>Show All: 66 modules have adjacent modules (blue), 1 has none (white)</b>. The same 66 as before the exit: on this level the exit changed nothing but the entry points.</li></ol>

<ol start="4"><li><b>Exit + All Adjacencies</b> makes every list again, so it asks first.</li></ol>

<img src="images/am-ml-all-ask.png" alt="The question: Do you want to regenerate adjacent module data? Yes and No" width="1008">

The question: <b>Do you want to regenerate adjacent module data? This will mess up any one-way adjacencies that have been set up.</b>
<ol><li value="1">After <b>Yes</b> the status line says: <b>Adjacent module data for every module: 66 modules made (182 entries), 38 had no module data; Entry points calculated: 185 worked out, 185 changed; Saved a copy: Stranded-edited.rif</b>.</li><li value="2">A hand-made pair that the editor's meeting test does not find is lost by this row; the test is the editor's own port of inteng's, and finds between 94 and 99 of every 100 pairs of the stock levels (from the editor's code, not measured here).</li></ol>

<img src="images/am-showall-all.png" alt="Show All after Exit + All Adjacencies: the same blue picture" width="1008">

<b>Show All</b> after <b>Exit + All Adjacencies</b>: again 66 modules with a list, 1 without.

#### Making a module current, and seeing its neighbours

<p>For: the module whose neighbours you want to see or change. Click it to pick it, then make it the current one. The camera for the pictures is the one 9 m out, so the module and its neighbours are all in view.</p>
<ol><li>Click the module (here the start room). The status line says which one: <b>Picked: module 59 (base1b), 2.9 m away</b>.</li><li>The bar's <b>Base</b> menu: <b>Set Current</b>.</li></ol>

<img src="images/am-setcurrent-menu.png" alt="The Base menu with Set Current lit" width="800">

The row, lit.

<ol start="3"><li>The picked module is now the current one, and its list is written. Its neighbours turn yellow.</li></ol>

<img src="images/am-setcurrent.png" alt="The current module's neighbours drawn in yellow, some lines in blue" width="1008">

Set Current.
<ol><li value="1">The status line: <b>Current module: base1b (4 adjacent modules)</b>.</li></ol>

#### Adding and taking away a neighbour

<p>For: a module that should (or should not) count as next to the current one. Pick it, then use the <b>Link</b> menu. Each <b>Add</b> or <b>Delete</b> lets go of the pick, so pick again before the next one.</p>
<ol><li>Pick a neighbour (here base1c, magenta). <b>Link &gt; Add</b> on a module already on the list says so.</li></ol>

<img src="images/am-add-menu.png" alt="The Link menu with Add lit: Add, Delete, Copy from VModules" width="800">

The row, lit.

<img src="images/am-add-listed.png" alt="The picked module in magenta among the yellow; the status line says it is on the list already" width="1008">

<b>Add</b> on a listed module.
<ol><li value="1">The status line: <b>Add: that module is on the list already</b>.</li></ol>

<ol start="2"><li><b>Link &gt; Delete</b> takes it off the list.</li></ol>

<img src="images/am-delete.png" alt="The same view after Delete: the neighbour's lines at the lower left are white, not yellow" width="1008">

<b>Delete</b>: the lines at the lower left, which were yellow, are white.
<ol><li value="1">The status line: <b>Delete: base1c is not adjacent any more (written into the level at Set Current, Find Not Done or Exit)</b>. The change is kept in the editor until then.</li><li value="2">With nothing picked, <b>Delete</b> says <b>Delete: pick a module that is on the list</b>.</li></ol>

<img src="images/am-delete-none.png" alt="The same view; the status line: Delete: pick a module that is on the list" width="1008">

<b>Delete</b> with nothing picked.

<ol start="3"><li>Pick base1c again and <b>Link &gt; Add</b>: it is a neighbour again, and its lines turn yellow.</li></ol>

<img src="images/am-add.png" alt="After Add: the neighbour's lines at the lower left are yellow again" width="1008">

<b>Add</b>.
<ol><li value="1">The status line: <b>Add: base1c is adjacent to base1b now (written into the level at Set Current, Find Not Done or Exit)</b>.</li></ol>

<ol start="4"><li>Pick the start room and <b>Base &gt; Set Current</b> again: the list is written. Its status line also says the entry points of the module were worked out and the level was saved (in the test run this page was made from, a copy of it: a hidden test run never writes over the file it opened).</li></ol>

#### Showing every module's state, and the ones with no neighbours

<p>For: finding what is left to do. <b>Show All</b> takes in the whole level, so its camera is the farthest of the three, 11 m out (farther, no place round the module is clear of the walls).</p>
<ol><li><b>Base &gt; Show All</b> paints every module that has a list blue and leaves the others white.</li></ol>

<img src="images/am-showall-menu.png" alt="The Base menu with Show All lit" width="800">

The row, lit.

<img src="images/am-showall.png" alt="Everything drawn in blue, a few white lines at the bottom left" width="1008">

Show All.
<ol><li value="1">The status line: <b>Show All: 66 modules have adjacent modules (blue), 1 has none (white)</b>.</li></ol>

<ol start="2"><li><b>Base &gt; Find Not Done</b> lists the modules that have no neighbours.</li></ol>

<img src="images/am-findnotdone.png" alt="A list window titled Modules without adjacent modules, with one name" width="1008">

Find Not Done.
<ol><li value="1">The window: <b>Modules without adjacent modules</b>, here one name. <kbd>Esc</kbd> gives the list up and chooses nothing.</li></ol>

#### Drawing

<p>For: how the view is drawn and how far.</p>
<ol><li><b>Misc &gt; Toggle View Distance</b> shows the view distance at the top left of the screen: <b>View Distance :173 (J and M change it)</b>.</li></ol>

<img src="images/am-viewdistance.png" alt="The view with View Distance :173 at the top left" width="1008">

<b>Toggle View Distance</b>.

<ol start="2"><li><b>Misc &gt; Select by polygons</b>: <b>Select by polygons: off (a click takes the object whose centre is nearest the pointer)</b>. The picture changes little; the status words are the proof.</li></ol>

<img src="images/am-bypolygons.png" alt="The same view; the status line says Select by polygons: off" width="1008">

<b>Select by polygons</b>.

<ol start="3"><li><b>View Mode &gt; Polyline</b>: <b>Draw mode: polyline, every polygon a white line</b>. <b>View Mode &gt; Filled Polyline</b>: <b>Draw mode: filled polyline, the polygons with white lines</b>; a few lines of the view are different.</li></ol>

<img src="images/am-polyline.png" alt="Polyline mode: every polygon a white line" width="1008">

Polyline.

<img src="images/am-filled.png" alt="Filled polyline mode: the same view with some lines moved" width="1008">

Filled polyline.

#### Copy from VModules

<p>For: <b>Link &gt; Copy from VModules</b> does nothing useful: the status line says <b>The old editor never finished this item: its own handler does nothing, or only part of its job</b>.</p>

<img src="images/am-copyvm.png" alt="The status line: The old editor never finished this item" width="1008">

<b>Copy from VModules</b>.

#### Recalculate Entry Points, and leaving

<p>For: the entry points worked out again for the whole level.</p>
<ol><li><b>Misc &gt; Recalculate Entry Points</b>.</li></ol>

<img src="images/am-recalc-menu.png" alt="The Misc menu with Recalculate Entry Points lit" width="800">

The row, lit.

<ol start="2"><li>A window says the entry points are calculated.</li></ol>

<img src="images/am-recalc.png" alt="The window: Entry points calculated, with Ok" width="1008">

The window.
<ol><li value="1">The status line: <b>Entry points calculated: 192 worked out, 27 changed</b>.</li></ol>

<ol start="3"><li>Click <b>Ok</b>. The level is saved. In the test run this page was made from, the status line reads <b>Entry points calculated: 192 worked out, 27 changed; Saved a copy: Stranded-edited.rif</b>, because a hidden test run writes a copy in its own folder and never the file it opened; the editor you run writes over the level you opened and keeps the one before as <code>.bak</code> (see Install &amp; Basics, Save).</li><li><b>Mode &gt; Exit</b> goes back to Construction.</li></ol>

<img src="images/am-exit.png" alt="Construction, with the four text lines at the top left" width="1008">

Back in Construction.

#### Seeing the entry points: the Waypoint screen

<p>This screen draws no entry point. They are drawn on the <b>Waypoint</b> screen, on its AI modules page: pick a module, right-click, <b>Edit Module</b>, and the entry points of that AI module are the small orange cubes. (See the Waypoint section: its <b>Entry points</b> menu has <b>Fly</b>, <b>Delete</b> and <b>Recalculate all</b>.)</p>

<img src="images/am-entry-stop3.png" alt="Waypoint's AI modules page: the AI module in yellow, two orange cubes among its modules" width="1008">

The AI module of the start room, from 11 m out. The orange cubes are two of its entry points.

<img src="images/am-entry-stop2.png" alt="The same from 9 m: the same two orange cubes, nearer" width="1008">

The same, from 9 m.

[Back to the contents](#contents)

---

## Path

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe). Behaviour is traced from inteng's own code.

<p><b>Patrol routes.</b> A path is a named route through modules; a marine, or a predator the computer plays, follows it once its strategy is given that
path (<b>Select Path</b> in Strategy) with a patrolling mission.</p>

#### Near and far: how a marine walks its path

<p>A path is a list of modules, and a marine on patrol makes for the next module on it, in the player's sight or out of it.
<b>Near</b> (in a module the game is drawing) it walks there, steered every frame. <b>Far</b> (anywhere else) the game does not walk it:
on a timer the marine is moved on by one module. Either way it passes from module to module through the neighbours and entry points of
<a href="#adjacent-modules">Adjacent Modules</a>, which is why the editor puts the rooms between two modules onto the path for you.</p>

<p>A predator the computer plays walks a path the same way. Aliens and xenoborgs never follow a path. Out of sight aliens follow the player's scent from room to room; in sight they use their room's waypoints
(<a href="#waypoint">Waypoint</a>).</p>

#### Making a patrol route

<p>For: the rooms a marine, or a predator the computer plays, patrols (aliens never follow a path). A path is a list of <b>modules</b> (rooms), not of points: you pick a room, add it, pick the next one, add it. This part was written from a test run of this build on Stranded, from its start room. Each menu row is shown lit, then what it does. Everything here is what the editor shows; none of it was played in the game.</p>
<ol><li>Put the camera inside a room: Path picks the room the camera is in (a camera outside every room picks nothing: the status line says <b>Nothing there to pick</b>). Then <b>Mode, Path</b> on the first screen.</li></ol>

<img src="images/lsp-mode-menu.png" alt="The Mode menu on the first screen with Path lit; the room is drawn as lines" width="1008">

<img src="images/lsp-entered.png" alt="The Path screen: the room drawn as lines, the status line says Path" width="1008">

The Path screen. The status line says <b>Path</b>; top left, the view distance.

<ol start="2"><li>Click in the view: the module the camera is in is picked (it turns purple).</li></ol>

<img src="images/lsp-picked.png" alt="A module picked: its lines purple, its number written at the top right, its name top left" width="1008">

A module picked: <b>Picked: module 59</b>, then its name and how far away it is.
<ol><li value="1">The module's lines, purple.</li><li value="2">Its number, top right; its name, top left.</li></ol>

<ol start="3"><li>Right-click: the pop-up of the screen's six rows. <b>Create Path</b> asks for a name (optional).</li></ol>

<img src="images/lsp-popup-create.png" alt="The pop-up with its six rows, Create Path lit" width="1008">

<img src="images/lsp-name-prompt.png" alt="The window Name of path (optional) with a text box, Ok and Cancel" width="1008">

Type a name and press <kbd>Enter</kbd>. The path takes a number no other path of the level uses, and the status line says <b>Path :0  Patrol: a new path</b>: it is in the level once a module is added.

<img src="images/lsp-new-path.png" alt="The new path: its number and name are written top left, the picked module still purple" width="1008">

<ol start="4"><li>Click the room, then press <kbd>L</kbd> (the pop-up's <b>Add Module</b> does the same). The module joins the path (blue) and the pick is cleared.</li></ol>

<img src="images/lsp-added-one.png" alt="The module on the path: its lines blue, its name listed under the path's name top left" width="1008">

The path with one module: <b>Path :0  Patrol (1 module(s))</b>. Top left, the path's number and name, then the name of each of its modules.

<ol start="5"><li>Move the camera into the next room (here, forward with <kbd>A</kbd> held) and click it.</li></ol>

<img src="images/lsp-picked-next.png" alt="The next module picked: purple, Module 2 at the top right, the path's first module still blue" width="1008">

The next module picked: <b>Picked: module 2</b>.

<ol start="6"><li>Right-click, <b>Add Module</b>. When the two modules are not neighbours the rooms between come with it, put in by the shortest route; they are marked as put in by the route, so <b>Delete Module</b> takes them off together with the module they lead to. (In this run the two rooms are neighbours, so nothing came between.)</li></ol>

<img src="images/lsp-popup-add.png" alt="The pop-up with Add Module lit, the picked module purple" width="1008">

<img src="images/lsp-added-two.png" alt="Two modules on the path, both blue, both named top left" width="1008">

The path with two modules: <b>Path :0  Patrol (2 module(s))</b>. Adding the module you are already in puts it on the path a second time; move on to the next room first.

#### How the route runs

<p>For: a marine that follows the path, once its strategy is given it with a patrolling mission.</p>
<ol><li>Right-click, <b>Properties</b>.</li></ol>

<img src="images/lsp-popup-properties.png" alt="The pop-up with Properties lit" width="1008">

<img src="images/lsp-properties.png" alt="The window Path Properties with the boxes Loop path (ticked) and Go back and forth, and Ok and Cancel" width="1008">

<b>Path Properties</b>: <b>Loop path</b> or <b>Go back and forth</b>: how the route goes on at its end, as the names say (it was not played in the game). <b>Loop path</b> is ticked when the path is new. Tick one and press <b>Ok</b>.

#### Taking a module off

<ol><li>Right-click, <b>Delete Module</b> (or press <kbd>D</kbd>): the last module goes, and with it every module before it that the route put in.</li></ol>

<img src="images/lsp-popup-delete-module.png" alt="The pop-up with Delete Module lit" width="1008">

<img src="images/lsp-deleted-module.png" alt="One module left on the path" width="1008">

One module left: <b>Path :0  Patrol (1 module(s))</b>.

#### Choosing a path, and deleting one

<ol><li>Right-click, <b>Select Path</b>: the window lists the level's paths by name; <kbd>Enter</kbd> takes the one lit.</li></ol>

<img src="images/lsp-popup-select.png" alt="The pop-up with Select Path lit" width="1008">

<img src="images/lsp-select-list.png" alt="The window Select Path with one row, Patrol" width="1008">

<ol start="2"><li>Right-click, <b>Delete Path</b> asks <b>Delete this path?</b>; <b>Yes</b> takes every module off the path and the path from the level.</li></ol>

<img src="images/lsp-popup-delete-path.png" alt="The pop-up with Delete Path lit" width="1008">

<img src="images/lsp-delete-confirm.png" alt="The window Delete this path? with Yes and No" width="1008">

<img src="images/lsp-path-deleted.png" alt="After Yes: the view without the path's blue lines, the status line says the path is deleted" width="1008">

The status line says <b>Path :0 is deleted from the level</b>: it stays in the editor's bytes until <b>Mode, Exit</b>.

#### Keys, the lines, and leaving

<ol><li><b>Keys, Keys</b>: the page of this screen's keys (<kbd>8</kbd>, <kbd>9</kbd>, <kbd>L</kbd>, <kbd>D</kbd>); a click puts it away.</li></ol>

<img src="images/lsp-keys-menu.png" alt="The Keys menu with Keys lit" width="1008">

<img src="images/lsp-keys-page.png" alt="The page of keys: 8 Polyline, 9 Filled Polyline, L Add selected module to path, D Delete last module from path" width="1008">

<ol start="2"><li><kbd>8</kbd> draws the level as lines, <kbd>9</kbd> as filled lines.</li></ol>

<img src="images/lsp-lines.png" alt="The level as lines" width="1008">

<b>Draw mode: polyline, every polygon a white line</b>.

<img src="images/lsp-filled.png" alt="The level as filled lines" width="1008">

<b>Draw mode: filled polyline, the polygons with white lines</b>.

<ol start="3"><li><b>Mode, Exit</b> goes back to the first screen and saves a copy of the level: <b>Saved a copy: Stranded-edited.rif; Camera position saved</b>.</li></ol>

<img src="images/lsp-exit-menu.png" alt="The Mode menu with Exit lit" width="1008">

<img src="images/lsp-exit.png" alt="The first screen" width="1008">

The first screen. In Strategy, give the marine, the predator or the generator of marines this path (<b>Select Path</b>) and a patrolling mission.

<details><summary><span>Every menu item and its state</span> <span><b>8</b> work · of 8</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Exit</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Keys</td><td><span>Works</span></td></tr><tr><td></td><td>Add Module</td><td><span>Works</span></td></tr><tr><td></td><td>Select Path</td><td><span>Works</span></td></tr><tr><td></td><td>Properties</td><td><span>Works</span></td></tr><tr><td></td><td>Delete Module</td><td><span>Works</span></td></tr><tr><td></td><td>Create Path</td><td><span>Works</span></td></tr><tr><td></td><td>Delete Path</td><td><span>Works</span></td></tr></tbody></table></div></details>

[Back to the contents](#contents)

---

## Waypoint

> Written from a test run of this build (Windows, hidden, a copy of Stranded). The camera stands outside the room for the pictures, 135 round and 45 up, so the room's walls are not between you and what is shown; the rows whose proof is the editor's words give the words. Every row is shown lit, then what it does. Everything here is what the editor shows; none of it was played in the game.

<p>Waypoint: the routes creatures take through a room. Aliens use them most, over walls and ceilings; marines and predators use them too. Each AI module (a group of the level's modules) has a list of alien waypoints, a list of ground waypoints and entry points. The bar across the top has <b>Mode</b>, <b>Entry points</b>, <b>Help</b> and <b>Alien auto waypoint</b>. The rest is in the pop-up of a right click, and it changes with the page you are on: the AI modules, the waypoints, the links.</p>

#### Near and far: when the game uses waypoints

<p>Waypoints are used only by a creature that is <b>near</b>: one in a module the game is drawing, where it really walks and crawls
(<a href="#adjacent-modules">Adjacent Modules</a> says how a <b>far</b> creature is moved). Every frame, a near creature in a room that has
waypoints asks them for its direction first: the box it is in, and the box to make for next, along the links. In a room with no
waypoints it heads straight for its target.</p>

<p>That is what waypoints are for: they let an alien take the walls and the ceiling, and get round a place where a straight line would
leave it stuck. A link made with one of the <b>Add Alien Link</b> rows is for aliens alone; a marine or a predator takes only the
plain links. The entry points, the orange cubes on this screen, belong to the far half: they are where a creature out of sight is set
down when it changes module.</p>

#### Picking a module, and making its AI module current

<p>For: everything starts with an AI module. Stand in a module of it (here, the start room) and click its floor.</p>
<ol><li>Click the floor. The status line: <b>Picked: module 59 (base1b), 1.9 m away</b>.</li><li>Right-click: <b>Edit Module</b>. The AI module of the picked module becomes the current one.</li></ol>

<img src="images/wp-editmodule-popup.png" alt="The pop-up of the AI modules page with Edit Module lit" width="800">

The pop-up of the AI modules page: <b>Edit Module</b>, <b>Add Module</b>, <b>Remove Module</b>, <b>Delete Waypoints</b> and <b>Delete All Waypoints</b>.
<ol><li value="1">The status line: <b>Edit Module: Waypoint mode: AI module 1 (14 modules)</b>.</li></ol>

<ol start="3"><li>The module is painted (yellow lines). Seen from outside the room:</li></ol>

<img src="images/wp-module-current.png" alt="The room seen from outside, with the current AI module drawn in yellow" width="1008">

The current AI module.

<ol start="4"><li><b>Add Module</b> and <b>Remove Module</b> need a pick first, and say so: <b>Add Module: pick the module to add in the view</b> and <b>Remove Module: pick a module of the current AI module</b>.</li></ol>

<img src="images/wp-addmodule-popup.png" alt="The same pop-up with Add Module lit" width="800">

<b>Add Module</b>, lit.

<ol start="5"><li><b>Help</b> shows the keys of the page on a black screen; a click closes it.</li></ol>

<img src="images/wp-keys-modules.png" alt="The keys of the AI modules page on a black screen" width="1008">

The keys.

#### Showing an AI module's waypoints

<p>For: to see and edit the waypoints, open the current AI module's list.</p>
<ol><li>Pick the room's floor again, then <b>Mode &gt; Show Alien Waypoints</b>.</li></ol>

<img src="images/wp-show-menu.png" alt="The Mode menu with Show Alien Waypoints lit" width="800">

The row, lit.

<ol start="2"><li>The list opens. The status line: <b>Waypoints of AI module 1: alien list of 63</b>. The pop-up now holds the waypoints page: <b>Set Base</b>, <b>Help</b>, <b>Edit Extents</b>, <b>Create Waypoint</b>, <b>Delete Waypoint</b>, <b>Flags</b> and <b>Hightlight link flag</b> (the editor spells it as inteng did).</li></ol>

<img src="images/wp-waypoints.png" alt="The AI module's waypoints seen from outside the room, with green lines" width="1008">

The module's waypoints.

<ol start="3"><li><b>Help</b> on this page lists the keys of the waypoints page (<kbd>C</kbd> create, <kbd>S</kbd> set base, <kbd>L</kbd> add link, <kbd>W</kbd> can crawl, <kbd>Y</kbd> the link highlight and more); a click closes it.</li></ol>

<img src="images/wp-keys-waypoints.png" alt="The keys of the waypoints page on a black screen" width="1008">

The keys.

<ol start="4"><li><b>Mode &gt; Show Ground Waypoints</b> shows the ground list instead: <b>Waypoints of AI module 1: ground list of 0</b>. <b>Mode &gt; Exit</b> goes back to the AI modules page: <b>AI modules: Waypoint mode: pick a module, then Edit Module</b>.</li></ol>

#### Making a waypoint

<p>For: a new waypoint, sized in the views.</p>
<ol><li>Right-click: <b>Create Waypoint</b>.</li></ol>

<img src="images/wp-create-popup.png" alt="The waypoints page's pop-up with Create Waypoint lit" width="800">

The row, lit.
<ol><li value="1">The status line: <b>Waypoint 63 made at base's place: drag in two of the views to size it</b>. Until it is sized no pop-up row works.</li></ol>

<ol start="2"><li>Drag in the top view (the left half of the window) for two axes of the box.</li></ol>

<img src="images/wp-size-top.png" alt="The top view in the left half with the new box being sized" width="1008">

The top view.
<ol><li value="1">The status line: <b>Waypoint 63: size it in another view</b>.</li></ol>

<ol start="3"><li>Drag in the strip above it for the third axis. The box is made.</li></ol>

<img src="images/wp-size-strip.png" alt="The strip above the top view, the third axis dragged" width="1008">

The strip.
<ol><li value="1">The status line: <b>Waypoint 63 made</b>.</li></ol>

<img src="images/wp-new-box.png" alt="The new waypoint's box, seen from outside the room" width="1008">

The new box.

<ol start="4"><li><b>Reset Waypoint Centre</b>: <b>Waypoint 63: the aim point is back in the middle of the box</b>. <b>Finish Extent Edit</b>: <b>Edit Extents finished: Waypoints of AI module 1: alien list of 64, current 63</b>.</li></ol>

<img src="images/wp-finish-extent.png" alt="After Finish Extent Edit: the box in place" width="1008">

Extents finished.

<ol start="5"><li><b>Delete Waypoint</b> takes the new one out: <b>Waypoint 63 deleted</b>.</li></ol>

#### Linking two waypoints

<p>For: a link is made from the base waypoint to another.</p>
<ol><li>Pick waypoint 1 (its box in the middle of the view): <b>Waypoint 0 is the current one</b> (the status counts from 0). Right-click, <b>Set Base</b>: <b>Base is waypoint 0: pick another, then an Add Link item</b>. The pop-up now holds the links page. (No picture: the base's box does not stand out from the room's many lines, so the status words are the proof.)</li></ol>

<ol start="2"><li>Pick waypoint 2: <b>Waypoint 1 is the current one</b>. Right-click, <b>Add Link</b>. The links page also has <b>Add Link - 1 way</b>, <b>Add Alien Link</b>, <b>Add Alien Link - 1 way</b>, <b>Add Deviation Link</b>, <b>Add Deviation Link - 1 way</b> and <b>Delete Link</b>.</li></ol>

<img src="images/wp-addlink-popup.png" alt="The links page's pop-up with Add Link lit" width="800">

<b>Add Link</b>, lit.

<ol start="3"><li>The status line: <b>Link between 0 and 1</b>. (No picture: a link is one green line among the room's many green lines, so the status words are the proof, here and for <b>Delete Link</b> below.)</li></ol>

<ol start="4"><li><b>Delete Link</b> takes it away: <b>Link between 0 and 1 deleted</b>.</li></ol>

#### Flags and the link highlights

<p>For: the Can Crawl flag of a waypoint, and a view that paints the links of one kind (the pop-up's <b>Hightlight link flag</b>, spelled as inteng did).</p>
<ol><li>Pick a waypoint. Right-click, <b>Flags</b>, <b>Add Can Crawl</b>. The editor says the flag never worked in the original tool, and offers the module's airduct flag instead.</li></ol>

<img src="images/wp-cancrawl-box.png" alt="The Can Crawl box with Apply Module Flag and No" width="1008">

The box. The text list at the top left of the screen now has a line <b>Can Crawl</b>: the waypoint has the flag.
<ol><li value="1">The status line: <b>Can Crawl on for waypoint 0</b>.</li><li value="2">Answer <b>No</b>: <b>Can Crawl on for waypoint 0: the module left as it is (no Airduct)</b>.</li></ol>

<ol start="2"><li><b>Flags</b>, <b>Remove Can Crawl</b> asks nothing; it takes the flag off the waypoint: <b>Can Crawl off for waypoint 0</b>.</li></ol>

<img src="images/wp-cancrawl-off.png" alt="The same waypoint, the text list at the top left without the Can Crawl line" width="1008">

Can Crawl off: the <b>Can Crawl</b> line is gone from the text list at the top left.

<ol start="3"><li><b>Hightlight link flag</b> (the editor spells it as inteng did) paints the links of one kind yellow. <b>Alien</b>: <b>Waypoints of AI module 1: alien list of 63, current 0, Highlight Alien Link</b>.</li></ol>

<img src="images/wp-highlight-alien.png" alt="The link of the waypoint painted yellow instead of green" width="1008">

<b>Alien</b>: the link line of the current waypoint is yellow here, where it is green in the next picture.

<ol start="4"><li><b>Deviation allowed</b>: <b>...current 0, Highlight Deviation Link</b>.</li></ol>

<img src="images/wp-highlight-dev.png" alt="The same view with the links green" width="1008">

<b>Deviation allowed</b>: no line in this view is yellow, so the waypoint has no deviation link here.

#### The entry points menu

<p>For: the places the aliens may come in from, between AI modules.</p>

<img src="images/wp-entry-menu.png" alt="The Entry points menu: Fly, Delete, Recalculate all" width="800">

The menu: <b>Fly</b>, <b>Delete</b> and <b>Recalculate all</b>.

<ol><li><b>Delete</b> with fewer than two modules picked: <b>Entry points &gt; Delete: pick two modules (Shift+click): the AI modules of them lose the entry points between them</b>.</li><li><b>Fly</b>: <b>Fly: pick an entry point first (click one of the orange cubes)</b>.</li><li><b>Recalculate all</b>: <b>Recalculate all: Entry points calculated: 192 worked out, 27 changed</b>.</li></ol>

#### Alien auto waypoint

<p>For: the plotting of waypoints by the editor. The bar's <b>Environment</b> and <b>All stock maps</b> start a plot of every AI module, so this run only lit them. <b>Modules</b> opens a window to plot chosen ones.</p>

<img src="images/wp-auto-modules.png" alt="The Alien auto waypoint window: names, counts and sizes, Ok and Cancel" width="1008">

<b>Alien auto waypoint &gt; Modules</b>.
<ol><li value="1">Typing one module's name and <b>Ok</b>: <b>Auto-plot: 0 AI modules written, 0 refused, 1 kept, already linked (tick Overwrite already linked modules to plot them)</b>.</li></ol>

#### Taking waypoints away

<p>For: the last rows of the pop-up, which empty the copy of the level the run works on.</p>
<ol><li>The module with its 63 waypoints.</li></ol>

<img src="images/wp-63.png" alt="The module's waypoints from outside the room: the same view as the list" width="1008">

Before: the module's waypoints in green, the same view as the one that showed the list.

<ol start="2"><li>Back on the AI modules page, <b>Delete Waypoints</b> asks first, with the count.</li></ol>

<img src="images/wp-delete-ask.png" alt="The question: delete the 63 alien waypoints of AI module 1?" width="1008">

The question.
<ol><li value="1">After <b>Yes</b>: <b>Deleted 63 alien waypoints of 1 AI module; not saved yet (Mode &gt; Exit saves it)</b>. <b>Show Alien Waypoints</b> now says <b>Waypoints of AI module 1: alien list of 0</b>.</li></ol>

<img src="images/wp-none.png" alt="The module with no waypoints, seen from outside the room" width="1008">

After.

<ol start="3"><li><b>Delete All Waypoints</b> asks with the count of every AI module.</li></ol>

<img src="images/wp-deleteall-ask.png" alt="The question: delete the alien waypoints of every AI module?" width="1008">

The question.
<ol><li value="1">After <b>Yes</b>: <b>Deleted 183 alien waypoints of 7 AI modules; not saved yet (Mode &gt; Exit saves it)</b>.</li></ol>

[Back to the contents](#contents)

---

## Strategy

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe). Behaviour is traced from inteng's own code.

<p>Giving things their behaviour: doors, lifts, switches, enemies, generators, messages, objectives. Go in with
<b>Mode, Strategy Data, Normal</b> (or <b>No Textures</b>: the level as white lines, easier to click through).</p>

#### Making a new switch open the bunker's front doors

> Written from test runs of this build (Windows, Direct3D 9) on Stranded: the bunker, its switches and its doors. Each menu row is shown lit in its menu, then what it does. Everything here is what the editor shows; none of it was played in the game.

<p>For: a switch you make yourself that has the same two targets as the level's own switch 1: <code>Door 01</code> and <code>Door 02</code>, the track objects of the bunker's front door. A switch is an object with a <b>Multi Switch</b> strategy; the doors are the objects it points at.</p>
<ol><li><b>Object Placement</b>, in Stranded: the bunker, seen from above.</li></ol>

<img src="images/st-new-bunker-op.png" alt="Object Placement on Stranded: the bunker from above, 135 round and 45 up" width="1008">

The bunker, in Object Placement.
<ol><li value="1">The bunker: its object is <code>bunky0</code> (read in the second part below).</li></ol>

<ol start="2"><li>Put the camera in front of a switch of the level. Here it is <code>switch 1</code>, seen from 1 m. Nothing is picked yet.</li></ol>

<img src="images/st-new-switch1.png" alt="Object Placement: switch 1 seen from 1 m, before the click" width="1008">

Switch 1 from 1 m, before the click.

<ol start="3"><li>Left click the switch. It is drawn red with the gizmo on it, and the panels name it.</li></ol>

<img src="images/st-new-switch1-picked.png" alt="Object Placement: switch 1 picked, red, with its name and strategy in the panels" width="1008">

After the click on <code>switch 1</code>.
<ol><li value="1">The picked object, red, with the gizmo.</li><li value="2">Left: its name (<code>switch 1</code>), and what it is in.</li><li value="3">Right: its strategy, <b>Multiple Target Switch</b>, Mode <b>Toggle</b>, <b>Targets: 2</b>.</li><li value="4">The status line: <b>Picked: object ..., 0.9 m away</b>.</li></ol>

<ol start="4"><li><b>Create, With shape, Selected</b>: a copy of the picked object. It asks for a name.</li></ol>

<img src="images/st-new-withshape-selected-menu.png" alt="The Create menu with With shape open and Selected lit" width="1008">

<img src="images/st-new-name.png" alt="After Selected: the Name Object window" width="1008">

The window asks for the new object's name.

<ol start="5"><li>Type a name (here <code>sw3</code>) and press <kbd>Return</kbd>. The copy is made at the view.</li></ol>

<img src="images/st-new-made.png" alt="After the name: the status line says Object sw3 was made at the view; the panels name sw3" width="1008">

The copy, <code>sw3</code>.
<ol><li value="1">Left: <b>Num Objects</b> is 67 (it was 66), and the object named is <code>sw3</code>.</li><li value="2">Right: the copy came with switch 1's strategy: <b>Multiple Target Switch</b>, <b>Toggle</b>, <b>Targets: 2</b>. Step 9 replaces it.</li><li value="3">The status line: <b>Object sw3 made at the view (a copy of the whole object: its shape has no outside file name)</b>.</li></ol>

<ol start="6"><li><b>Mode, Exit</b>: back to the first screen.</li></ol>

<img src="images/st-new-exit-menu.png" alt="The Mode menu with Exit lit" width="1008">

<img src="images/st-new-exit.png" alt="The first screen: the level as white lines" width="1008">

The first screen.

<ol start="7"><li><b>Mode, Strategy Data, Normal</b>.</li></ol>

<img src="images/st-new-sd-normal-menu.png" alt="The Mode menu with Strategy Data open and Normal lit" width="1008">

<img src="images/st-new-sd-normal.png" alt="Strategy Data: the level in green, the status line says Strategy Data" width="1008">

Strategy Data.
<ol><li value="1">Objects that have a strategy are drawn green.</li><li value="2">The status line: <b>Strategy Data</b>.</li></ol>

<ol start="8"><li><b>Find Object, Find Object</b>: the level's objects by name. Click <code>sw3</code>.</li></ol>

<img src="images/st-new-find-menu.png" alt="The Find Object menu lit on the bar" width="1008">

<img src="images/st-new-find.png" alt="Select Object: the list of the level's objects by name, with sw3 between stry4 and swfl" width="1008">

The list: <code>sw3</code> is there.

<img src="images/st-new-sw3-selected.png" alt="Strategy Data: the bunker from above, with sw3 named in the panel" width="1008">

<code>sw3</code> is the current object.
<ol><li value="1">Its name and its ID, top left.</li><li value="2">The switch itself is inside the bunker, so it is not seen from here. The forms that follow open over this view.</li></ol>

<ol start="9"><li>Right click, <b>Assign Strategy</b>. The copy has one already, so it asks first: <b>Yes</b>.</li></ol>

<img src="images/st-new-assign-menu.png" alt="The right-click menu with Assign Strategy lit" width="1008">

<img src="images/st-new-replace.png" alt="Object already has a strategy. Would you like to replace it?" width="1008">

<b>Object already has a strategy. Would you like to replace it?</b>

<ol start="10"><li>The kinds this object can take are listed. Click <b>Multi Switch</b>.</li></ol>

<img src="images/st-new-kinds.png" alt="Select Strategy: Platform Lift, Multi Switch, Linked Switch, Track Object, Track Object (Destructable), Fan, Placed Object" width="1008">

The kinds a placed object may take.

<ol start="11"><li>The Multi Switch's form opens at once, with no target.</li></ol>

<img src="images/st-new-multi-empty.png" alt="sw3: Multiple Target Switch, empty: Rest State Off, Mode Wait, no targets" width="1008">

A new Multi Switch.
<ol><li value="1">Rest State <b>Off</b>, Mode <b>Wait</b>, Switch off message <b>Reversed (default)</b>. (Switch 1's form, below, reads Toggle and Same as switch on: click a line to change it.)</li><li value="2">The line <b>+</b> <b>Pick</b> <i>add a target</i>: the next steps use <b>+</b>.</li></ol>

<ol start="12"><li>Click <b>+</b>: the level's objects are listed. Click <code>Door 01</code>. Click <b>+</b> again and click <code>Door 02</code>.</li></ol>

<img src="images/st-new-pick-list.png" alt="Select Object after +: the level's objects, with Door 01 and Door 02 in the first column" width="1008">

The list of targets.

<img src="images/st-new-targets.png" alt="sw3: Multiple Target Switch with Door 01 - Track object and Door 02 - Track object as targets" width="1008">

Both doors are targets.
<ol><li value="1">Each target is a line: its name and kind, <b>Pick</b>, its <b>On</b> box (marked), <b>Extra data...</b>, <b>Duplicate</b>, <b>Remove</b>.</li><li value="2"><b>Ok</b> closes the form.</li></ol>

<ol start="13"><li>Click <b>Ok</b>. To see what was set, right click, <b>Edit Strategy</b>.</li></ol>

<img src="images/st-new-edit-menu.png" alt="The right-click menu with Edit Strategy lit" width="1008">

<img src="images/st-new-edit.png" alt="Edit Strategy: the form shows Door 01 and Door 02 as targets, both On" width="1008">

Edit Strategy shows the two targets, both on. <kbd>Esc</kbd> closes it.

<ol start="14"><li>Right click, <b>Save</b>.</li></ol>

<img src="images/st-new-save-menu.png" alt="The right-click menu with Save lit" width="1008">

<img src="images/st-new-saved.png" alt="After Save: the status line says Saved a copy: Stranded-edited.rif" width="1008"> This example ran on a copy of the level, which the status line names.

The status line: <b>Saved a copy: Stranded-edited.rif</b>.

#### Reading what a level already does

<p>For: learning from a level's own strategies. Pick an object (<b>Find Object</b>, as above), right click, <b>Edit Strategy</b>: the form says what it is and what it does. Stranded has three groups worth reading.</p>

<p><b>The carrier and its switch: bunky0 and swfl</b></p>
<ol><li>Find <code>bunky0</code> (the bunker). It is red when picked.</li></ol>

<img src="images/st-read-bunky0.png" alt="Strategy Data: bunky0 picked, drawn red with the gizmo, named in the panel" width="1008">

<code>bunky0</code> picked.
<ol><li value="1">The object, red, with the gizmo.</li><li value="2">Its name and ID, top left.</li></ol>

<ol start="2"><li>Right click, <b>Edit Strategy</b>.</li></ol>

<img src="images/st-read-edit-menu.png" alt="The right-click menu with Edit Strategy lit" width="1008">

<img src="images/st-read-bunky0-form.png" alt="bunky0 : Track (Destructable): Point Effects, Integrity 0, Destruct Target on, Destruct Target none" width="1008">

<code>bunky0</code>'s form.
<ol><li value="1">The title: <b>bunky0 : Track (Destructable)</b>, a track object that can be destroyed.</li><li value="2"><b>Point Effects</b>: none; <b>+</b> adds one.</li><li value="3"><b>Integrity</b>: 0 (0 or more).</li><li value="4"><b>Destruct Target on</b> is not ticked, and the <b>Destruct Target</b> is (none): no target is set.</li></ol>

<ol start="3"><li>Find <code>swfl</code>, the switch of the carrier, and read its form the same way.</li></ol>

<img src="images/st-read-swfl-form.png" alt="swfl : Multiple Target Switch: Toggle, targets bunky0 - Destructable track object and msg - Message" width="1008">

<code>swfl</code>'s form.
<ol><li value="1"><b>swfl : Multiple Target Switch</b>: Rest State <b>Off</b>, Mode <b>Toggle</b>, Switch off message <b>Same as switch on</b>.</li><li value="2">Its first target is <code>bunky0</code>, a <b>Destructable track object</b>, <b>On</b>.</li><li value="3">Its second target is <code>msg</code>, a <b>Message</b>, <b>On</b>.</li><li value="4"><b>Links</b>: None.</li></ol>

<p><b>A switch and the door it targets: swtopdr and base</b></p>
<ol><li>Find <code>swtopdr</code>. It is the square frame on the bunker's roof, seen here from 1.5 m with its red part picked.</li></ol>

<img src="images/st-read-swtopdr.png" alt="Strategy Data: swtopdr picked, from 1.5 m, with the gizmo on its red part" width="1008">

<code>swtopdr</code> picked.

<ol start="2"><li>Right click, <b>Edit Strategy</b>.</li></ol>

<img src="images/st-read-swtopdr-form.png" alt="swtopdr : Multiple Target Switch: Toggle, targets base - Door, palm2 - Destructable track object, palmtree0 - Track object" width="1008">

<code>swtopdr</code>'s form.
<ol><li value="1"><b>swtopdr : Multiple Target Switch</b>, Mode <b>Toggle</b>, Switch off message <b>Same as switch on</b>.</li><li value="2">Three targets, each <b>On</b>: <code>base</code> (a <b>Door</b>), <code>palm2</code> (a <b>Destructable track object</b>) and <code>palmtree0</code> (a <b>Track object</b>).</li></ol>

<ol start="3"><li>Find <code>base</code>, the door, and read its form.</li></ol>

<img src="images/st-read-base.png" alt="Strategy Data: base picked, drawn red" width="1008">

<code>base</code> picked.

<img src="images/st-read-base-form.png" alt="base : Door: Proximity door, Door is locked, Door is vertical (standard), time to open 1, time to close 0.5" width="1008">

<code>base</code>'s form.
<ol><li value="1"><b>base : Door</b>: Door <b>Proximity door</b>, Lock <b>Door is locked</b>, Way <b>Door is vertical (standard)</b>.</li><li value="2">Time to open <b>1</b> and time to close <b>0.5</b> (each 0.1 to 25.5).</li></ol>

<p><b>The front door: switch 1, Door 01 and Door 02</b></p>
<p>Switch 1 is the one picked in the first part, step 3.</p>
<ol><li>Find <code>switch 1</code>, right click, <b>Edit Strategy</b>.</li></ol>

<img src="images/st-read-switch1-form.png" alt="switch 1 : Multiple Target Switch: Toggle, targets Door 01 - Track object and Door 02 - Track object" width="1008">

<code>switch 1</code>'s form.
<ol><li value="1"><b>switch 1 : Multiple Target Switch</b>: Rest State <b>Off</b>, Mode <b>Toggle</b>, Switch off message <b>Same as switch on</b>.</li><li value="2">Two targets, both <b>On</b>: <code>Door 01</code> and <code>Door 02</code>, each a <b>Track object</b>.</li></ol>

<ol start="2"><li>Find <code>Door 01</code> and read its form.</li></ol>

<img src="images/st-read-door01-form.png" alt="Door 01 : Track: Point Effects, none" width="1008">

<code>Door 01</code>'s form.
<ol><li value="1"><b>Door 01 : Track</b>: a track object with no <b>Point Effects</b>.</li></ol>

#### A virtual switch

<p>For: a switch that has no shape of its own: a <b>virtual object</b>, made beside the selected object. The new switch below is wired to the same two doors as switch 1.</p>
<ol><li>Pick <code>bunky0</code> (<b>Find Object</b>, as above; it is red, first picture of the second part). The virtual object is made beside the object that is picked.</li>
<li>Right click, <b>Create Virtual Object, Front</b>. The cascade lists <b>Here</b>, <b>Above</b>, <b>Below</b>, <b>Left</b>, <b>Right</b>, <b>Front</b> and <b>Behind</b>.</li></ol>

<img src="images/st-virt-create-menu.png" alt="The right-click menu with Create Virtual Object lit and its cascade open: Here, Above, Below, Left, Right, Front, Behind" width="1008">

<img src="images/st-virt-name.png" alt="Type name for new virtual object" width="1008">

<b>Type name for new virtual object</b>.

<ol start="3"><li>Type the name (here <code>sw3</code>) and click <b>Ok</b>.</li></ol>

<img src="images/st-virt-made.png" alt="The new virtual switch: two blue planes beside bunky0, with the status line" width="1008">

The new switch.
<ol><li value="1">Its mark: two blue planes, beside <code>bunky0</code>.</li><li value="2">The status line: <b>Virtual object sw3 is in the level (kept in the editor's bytes until Save &gt; Save); the game uses it once a strategy is assigned to it</b>.</li></ol>

<img src="images/st-virt-marker.png" alt="The same new switch seen from 6 m back at 20 degrees: its blue marker" width="1008">

The same switch, seen from 6 m back.

<ol start="4"><li><b>Find Object, Find Object</b>, click <code>sw3</code> (the list now holds it; Create leaves <code>bunky0</code> picked). Right click, <b>Assign Strategy</b>.</li></ol>

<img src="images/st-virt-assign-menu.png" alt="The right-click menu with Assign Strategy lit" width="1008">

<img src="images/st-virt-kinds.png" alt="Select Strategy for a virtual object: Multi Switch, Linked Switch, Area Switch, Mission Objective, Message, Volume of Death, Self Destruct" width="1008">

The kinds a virtual object may take.

<ol start="5"><li>Click <b>Multi Switch</b>, then <b>+</b> and <code>Door 01</code>, <b>+</b> and <code>Door 02</code>, <b>Ok</b>, as in the first part. <b>Edit Strategy</b> shows what was set.</li></ol>

<img src="images/st-virt-targets.png" alt="sw3 : Multiple Target Switch with Door 01 and Door 02 as targets, both On" width="1008">

The virtual switch with its two doors.
<ol><li value="1">Mode <b>Wait</b>, Switch off message <b>Reversed (default)</b>, as a new Multi Switch starts.</li><li value="2">Targets <code>Door 01</code> and <code>Door 02</code>, both <b>On</b>.</li></ol>

<ol start="6"><li>To take the strategy off again: right click, <b>Delete Strategy</b>, and answer <b>Yes</b>.</li></ol>

<img src="images/st-virt-delete-menu.png" alt="The right-click menu with Delete Strategy lit" width="1008">

<img src="images/st-virt-delete-ask.png" alt="Are you sure you want to delete the strategy on this object? Yes, No" width="1008">

<b>Are you sure you want to delete the strategy on this object?</b>

<img src="images/st-virt-deleted.png" alt="After Yes: the switch's marker is still there, the status line says the strategy is deleted" width="1008">

The status line: <b>The object's strategy is deleted (kept in the editor's bytes until Save &gt; Save)</b>. The marker stays: the object is still in the level.

#### Copying a strategy to other objects

> Written from test runs of this build (Windows, Direct3D 9) on Stranded: <code>switch 1</code>, the front door's switch, copied onto <code>switch 2</code>. Each menu row is shown lit in its menu, then what it does.

<p>For: giving other objects the same strategy as one you have already set up, without making each by hand. Here <code>switch 2</code> gets the Multi Switch of <code>switch 1</code>, with the same two doors as targets.</p>
<ol><li>The source: <b>Find Object, Find Object</b>, and click <code>switch 1</code> in the list. The source is the current object.</li></ol>

<img src="images/st-copy-source-list.png" alt="Select Object: the list of the level's objects, with switch 1 and switch 2 in the last column" width="1008">

The list of the level's objects.

<ol start="2"><li>Right click, <b>Copy Strategy</b>.</li></ol>

<img src="images/st-copy-menu.png" alt="The right-click menu with Copy Strategy lit" width="1008">

<img src="images/st-copy-mode.png" alt="Copy mode: the words Press return when finished, top left, and Select objects to copy to" width="1008">

Copy mode.
<ol><li value="1"><b>Press return when finished</b>, top left: the targets you click are listed under it.</li><li value="2"><b>Select objects to copy to</b>, along the foot.</li></ol>

<ol start="3"><li>Click each target, one click each. A small object is clicked on its <b>drawn</b> polygons: <b>click the frame of an object that has a hole, not the hole</b>. A click in the opening goes through it and picks what is behind it. Here <code>switch 2</code> is a square frame with a hole in it:</li></ol>

<img src="images/st-copy-hole.png" alt="A click in the opening of switch 2's frame: the room's wall behind it is picked, drawn red, and the list says base" width="1008">

A click in the hole.
<ol><li value="1">The wall behind the frame, red: it was picked.</li><li value="2">The list says <b>base</b>, the room's module, not the switch. Return here would copy the strategy to the room.</li></ol>

<img src="images/st-copy-frame.png" alt="A click on the frame's left stroke: the frame is red and the list says switch 2" width="1008">

A click on the frame.
<ol><li value="1">The frame, red: picked.</li><li value="2">The list says <b>switch 2</b>.</li></ol>
<p>Shift and a click takes a target out of the list again.</p>

<ol start="4"><li>Press <kbd>Return</kbd>. The status line says how many objects got the strategy.</li></ol>

<img src="images/st-copy-done.png" alt="After Return: the status line says Copy Strategy: 1 object(s) got the strategy" width="1008">

After <kbd>Return</kbd>.
<ol><li value="1">The status line: <b>Copy Strategy: 1 object(s) got the strategy (kept in the editor's bytes until Save &gt; Save)</b>.</li><li value="2">The source, <code>switch 1</code>, is the current object again.</li></ol>

<ol start="5"><li>To see what the target holds now: <b>Find Object</b> the target, right click, <b>Edit Strategy</b>.</li></ol>

<img src="images/st-copy-edit-menu.png" alt="The right-click menu with Edit Strategy lit" width="1008">

<img src="images/st-copy-form.png" alt="switch 2 : Multiple Target Switch: Off, Toggle, Door 01 and Door 02 as targets, both On" width="1008">

The target's form afterwards.
<ol><li value="1"><b>switch 2 : Multiple Target Switch</b>: Rest State <b>Off</b>, Mode <b>Toggle</b>, Switch off message <b>Same as switch on</b>: the settings of <code>switch 1</code>.</li><li value="2">Targets <code>Door 01</code> and <code>Door 02</code>, each a Track object, both <b>On</b>.</li></ol>

<ul><li><b>When it asks.</b> If the target already has a strategy that does something, Copy asks first: <i>"... already has a strategy. Do you want to replace it?"</i> with <b>Yes All</b>, <b>Yes</b>, <b>No</b> and <b>No All</b>. It does not ask for a target that has none, or a Placed Object strategy with no target: that is replaced at once. In the run above <code>switch 2</code> held a Placed Object strategy with no target and was replaced without a question.</li>
<li>An object that cannot take the kind of strategy is passed by.</li>
<li>Copying changes the level only in the editor until <b>Save</b>.</li></ul>

#### Making a switch open a door

<p>For: a door that opens when the player uses a switch.</p>
<ol><li>A switch by the door: in <b>Object Placement</b>, <b>Object, Find</b> a switch of the level, put the camera where the new one goes,
<kbd>P</kbd>: a copy of it at the camera (its name first). <b>Mode, Exit</b>.</li>
<li><b>Mode, Strategy Data: Normal</b>. <b>Find Object</b> the door, right click, <b>Assign Strategy, Door</b> (<b>Yes</b> if it asks to replace).</li></ol>

<img src="images/sdmenu.png" alt="Strategy Data: the right button's menu" width="1008">

The right button's menu.
<ol><li value="1">The right button's menu: Assign Strategy is here.</li></ol>

<ol start="3"><li>Click line 1: a new Door is a <b>proximity door</b>; now it is a <b>switch-activated door</b>. <kbd>Esc</kbd>.</li></ol>
<div>

<img src="images/sddoorprox.png" alt="A new Door strategy: a proximity door" width="1008">

A new Door.
<ol><li value="1">Line 1: the kind of door. A new Door is a proximity door.</li></ol>

<img src="images/sddoorsw.png" alt="Line 1 clicked: a switch-activated door" width="1008">

Line 1 clicked.
<ol><li value="1">Now a switch-activated door (&quot;lift door&quot;).</li></ol>

</div>
<ol start="4"><li><b>Find Object</b> the switch, <b>Assign Strategy, Multi Switch</b>. <kbd>T</kbd>, click the door: it turns red. <kbd>Return</kbd>.</li></ol>

<img src="images/sdpick.png" alt="T, then a click on the door" width="1008">

The door picked.
<ol><li value="1">The door, red: picked as the switch's target.</li><li value="2">Its name.</li></ol>

<ol start="5"><li>The switch's view lists the door, on. <kbd>E</kbd> on that line: what the switch tells it. <b>Mode, Exit</b>, then <a href="#saving">Save</a>.</li></ol>

<img src="images/sdtargets.png" alt="The switch's view after Return" width="1008">

The switch and its target.
<ol><li value="1">Its target: the door, on.</li><li value="2">The view's keys: D, E, P, T, S.</li></ol>

<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>T</kbd></td><td>Pick the switch's targets in the view (Ctrl+T: from a list)</td></tr><tr><td><kbd>Return</kbd></td><td>Done picking</td></tr><tr><td><kbd>E</kbd></td><td>What the switch tells the target under the pointer</td></tr><tr><td><kbd>P</kbd></td><td>The switch's properties: timer, delays, rest state</td></tr><tr><td><kbd>S</kbd></td><td>A target on / off</td></tr><tr><td><kbd>D / Shift+D</kbd></td><td>Copy / remove a target</td></tr><tr><td><kbd>Esc</kbd></td><td>Leave the view</td></tr></tbody></table></div>
<ul><li><b>Find Object</b> takes the camera to the object.</li>
<li>A click takes the nearest polygon drawn: on an icon with a hole (the G), click its stroke.</li></ul>

#### A lift and its switch

<p>For: a platform lift the player starts with a switch.</p>
<ol><li>A switch by the lift, as for a door (step 1 above).</li>
<li><b>Find Object</b> the lift, right click, <b>Edit Strategy</b>. Click line 1: <b>Starts disabled</b>. <kbd>Esc</kbd>.</li></ol>

<img src="images/sllift.png" alt="The platform lift's page" width="1008">

The lift's page.
<ol><li value="1">Line 1, clicked: Starts disabled, so a switch starts it.</li></ol>

<ol start="3"><li><b>Find Object</b> the switch, <b>Assign Strategy, Multi Switch</b>, <kbd>T</kbd>: the lift is green. Click it: red. <kbd>Return</kbd>.
<b>Mode, Exit</b>, then Save.</li></ol>
<div>

<img src="images/sltarget.png" alt="T: the lift shown green" width="1008">

T.
<ol><li value="1">The lift, green: it has a strategy and can be a target.</li></ol>

<img src="images/slpicked.png" alt="The click: the lift red" width="1008">

The click.
<ol><li value="1">Clicked: red, picked.</li></ol>

</div>

#### An enemy with a mission

<p>For: a marine, predator or alien that guards, wanders or follows a path.</p>
<ol><li><b>Object Placement</b>, camera where it goes, <b>Create, AVP Bad Guy</b>, its name, <b>OK</b>. It starts as an alien.</li>
<li><kbd>E</kbd>: <b>Edit object properties</b>. The type and its subtype (a marine's weapon). <b>OK</b>, <b>Mode, Exit</b>.</li></ol>

<img src="images/seprops.png" alt="Edit object properties of a new bad guy" width="1008">

A marine with a Smartgun.
<ol><li value="1">Type of Object Marine, Subtype Smartgun.</li></ol>

<ol start="3"><li><b>Strategy Data</b>: <b>Find Object</b> it, right click, <b>Assign Strategy, Enemy</b>. Click the <b>Mission</b> line, pick one.
<kbd>Esc</kbd>, <b>Mode, Exit</b>, then Save.</li></ol>
<div>

<img src="images/semission.png" alt="The Mission line clicked: Select Mission Type" width="1008">

The missions.
<ol><li value="1">Wait then wander, Wander, Guard, Local Guard, Noncombatant, Path follower.</li></ol>

<img src="images/seguard.png" alt="The enemy on Local Guard" width="1008">

Local Guard.
<ol><li value="1">Its mission now.</li></ol>

</div>
<ul><li>Set the type first: an alien has one mission, <i>Wait then wander</i>.</li>
<li>Under the mission, its <b>Death Target</b>: what it sets off when killed.</li>
<li>Differences from inteng: <i>Edit object properties</i> no longer mangles text that isn't a number, wraps negative numbers, or saves 2.3 s as 2.2.</li></ul>

#### Lights driven by a switch

<p>For: a room's lights that flicker, strobe or switch when the player uses a switch.</p>
<ol><li><b>Strategy Data</b>: click the room's wall (the room turns red). Right click, <b>Assign Strategy, Lighting Effects</b>.</li></ol>

<img src="images/sxkinds.png" alt="Assign Strategy on a room" width="1008">

A room's kinds.
<ol><li value="1">A room's kinds: Lift, Door, Airlock, Switch Door, Lighting Effects.</li></ol>

<ol start="2"><li><b>Light FX</b>: the type (Random Flicker, Strobe, Switch, Flicky Switch), the fade up and down in seconds, the state it starts in.
<b>OK</b>, then <b>Ok</b> on inteng's <i>Radio num</i> note.</li></ol>

<img src="images/sxfx.png" alt="Light FX, filled in" width="1008">

Light FX.
<ol><li value="1">Its type (here Switch), the fade up and down in seconds, and which state it starts in.</li></ol>

<ol start="3"><li><b>Find Object</b> the switch, <kbd>E</kbd>, <kbd>T</kbd>, click the room's wall, <kbd>Return</kbd>. <b>Mode, Exit</b>, then Save.</li></ol>

<img src="images/sxtargets.png" alt="The switch with the room's lights as a target" width="1008">

The room's lights, a target.
<ol><li value="1">Its targets: a generator, and now the room's lights.</li></ol>

<ul><li>The lights are the room's own: its polygons are what fade, flicker or switch.</li></ul>

#### A trap: an area switch

<p>For: something that happens when the player walks into a place: an ambush, a drop, a door slamming.</p>
<ol><li><b>Strategy Data</b>: right click, <b>Create Virtual Object, Here</b>. Click its V, right click, <b>Assign Strategy, Area Switch</b>.</li></ol>

<img src="images/savnew.png" alt="A new Area Switch on a virtual object" width="1008">

A new Area Switch.
<ol><li value="1">The virtual object, now an Area Switch.</li><li value="2">No target yet.</li><li value="3">V: its trigger box.</li></ol>

<ol start="2"><li><kbd>V</kbd>: its trigger box. Click the room, <kbd>S</kbd>: the box fits it. <kbd>Shift</kbd>+click a face, <kbd>+</kbd> / <kbd>-</kbd>
move it. <kbd>Return</kbd>.</li></ol>

<img src="images/savbox.png" alt="V: the trigger box fitted to the room" width="1008">

The trigger box.
<ol><li value="1">The box's keys: S fit it to the room, X grow it to take the room in, Shift+click a face, + / - move it.</li><li value="2">Return or the right button ends.</li></ol>

<ol start="3"><li><kbd>T</kbd>, click what it sets off, <kbd>Return</kbd>. <kbd>P</kbd>: a <b>Time Delay</b> waits before it fires.
<b>Mode, Exit</b>, then Save.</li></ol>

<img src="images/savdrop.png" alt="Invasion's dropswitch, an Area Switch" width="1008">

Invasion's dropswitch.
<ol><li value="1">Time Delay: it fires 5 s after the player walks in.</li><li value="2">Its target: the dropship, a placed hierarchy.</li></ol>

<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>V</kbd></td><td>Edit the trigger box (in the switch's view)</td></tr><tr><td><kbd>Click</kbd></td><td>Pick a room (red)</td></tr><tr><td><kbd>S</kbd></td><td>The box fits the room</td></tr><tr><td><kbd>X</kbd></td><td>The box grows to take the room in</td></tr><tr><td><kbd>Shift+click</kbd></td><td>Pick a face of the box (green)</td></tr><tr><td><kbd>+ / -</kbd></td><td>Move the face (Shift: faster)</td></tr><tr><td><kbd>Return</kbd> or <kbd>right button</kbd></td><td>Done</td></tr></tbody></table></div>
<ul><li>E on a placed hierarchy target picks which of its sequences plays.</li></ul>

#### A door that needs two switches

<p>For: a door that opens only when every switch of a set is on.</p>
<ol><li>The switches, as in step 1 of <i>Making a switch open a door</i>, each given a switch strategy.</li>
<li><b>Create Virtual Object, Here</b>, right click, <b>Assign Strategy, Linked Switch</b>. <kbd>T</kbd>, click the door, <kbd>Return</kbd>.</li>
<li>Each switch: <kbd>T</kbd>, click the Linked Switch's V, <kbd>Return</kbd>. They appear under its <b>Links</b>. <b>Mode, Exit</b>, then Save.</li></ol>

<img src="images/slinked.png" alt="Genshd1's linktoeverything, a Linked Switch" width="1008">

A Linked Switch and its links.
<ol><li value="1">Its target.</li><li value="2">Links: the switches that target it.</li></ol>

<ul><li>The game fires the Linked Switch's target only when it and every switch under its Links are on.</li>
<li>At most 5 links. Its <kbd>P</kbd> is a switch's, but a Time Delay becomes a Timer, as inteng.</li></ul>

#### One switch, many targets

<p>For: one switch that does several things: opens doors, starts a generator, shows a message.</p>
<ol><li><b>Find Object</b> the switch (a <b>Multi Switch</b>), <kbd>E</kbd>, <kbd>T</kbd>, click each target in turn, <kbd>Return</kbd>.</li>
<li>Each target is <b>(on)</b> or <b>(off)</b>: <kbd>S</kbd> on its line changes it. <kbd>E</kbd> on it: its own request (open, close, lock: by its kind).</li></ol>

<img src="images/smulti.png" alt="Temple's exitmultiswitch, a Multi Switch" width="1008">

Temple's exit switch.
<ol><li value="1">Its targets, each (on) or (off): two doors, a message, another switch.</li><li value="2">Links: the switches that target it.</li><li value="3">Its keys.</li></ol>

<ul><li>Past 15 targets the list goes on pages: <kbd>Space</kbd> for the next.</li></ul>

#### A Volume of Death

<p>For: a place that kills whoever enters: a pit, a crusher, a vat.</p>
<ol><li><b>Strategy Data</b>: right click, <b>Create Virtual Object, Here</b>. Click its V, right click, <b>Assign Strategy, Volume of Death</b>.</li>
<li><kbd>V</kbd>: its box, as for an area switch. Click the room, <kbd>S</kbd> fits the box to it; <kbd>Shift</kbd>+click a face,
<kbd>+</kbd> / <kbd>-</kbd> move it. <kbd>Return</kbd>. <b>Mode, Exit</b>, then Save.</li></ol>

<img src="images/vodeath.png" alt="A Volume of Death's box" width="1008">

The Volume of Death's box.
<ol><li value="1">The box's keys, as for an area switch.</li><li value="2">Edit Volume of Death.</li></ol>

#### Picking and assigning

<ol><li><b>Click</b> an object: it becomes the current object (red), its name and "ID" top left. Objects with a strategy are green.
Icons count too: a V (virtual object), an S (sound), a G (generator), a skull (enemy).</li>
<li><b>Assign Strategy</b> (bar or right click): inteng's <i>Select Strategy</i> window offers only the kinds that object can take. An
object that has one asks <i>"Would you like to replace it?"</i>.</li>
<li>The kind's <b>view</b> opens: its lines, as inteng drew them. Click a line to change it; the keys at the bottom do the rest.
<kbd>Esc</kbd> or a right click ends the view.</li>
<li><b>Edit Strategy</b> opens it again; <b>Copy Strategy</b> to other objects; <b>Delete Strategy</b>; <b>Delete Multiple</b> by kind.</li>
<li><b>Find Object</b> lists every object with a strategy and every virtual object; <b>Find Errors</b> repairs targets that no longer exist.</li></ol>

#### The kinds

<div><table><thead><tr><th>Kind</th><th>Taken by</th><th>What it does</th></tr></thead><tbody><tr><td>Door (50)</td><td>a module</td><td>Opens by proximity or by a switch; can start locked.</td></tr><tr><td>Lift (51), Airlock (57)</td><td>a module</td><td>A lift with its doors and call switches.</td></tr><tr><td>Platform Lift (54)</td><td>a placed object</td><td>A platform moving on its track.</td></tr><tr><td>Switch Door (59)</td><td>a module</td><td>A door moved only by its switch.</td></tr><tr><td>Binary Switch (52)</td><td>a placed or virtual object</td><td>On / off, sending a request to one target. Properties (P): timer, delays, wait, toggle, security, rest state, the off message.</td></tr><tr><td>Linked Switch (61)</td><td>a placed or virtual object</td><td>A switch that only works when its linked switches are in the right state.</td></tr><tr><td>Multi Switch (66)</td><td>a virtual object</td><td>One switch, many targets, each with its own request. <span>next build</span></td></tr><tr><td>Area Switch (68)</td><td>a virtual object</td><td>A Multi Switch fired by the player entering its area. <span>coming</span></td></tr><tr><td>Lighting Effects (64)</td><td>a module</td><td>Lights that flicker, pulse or switch.</td></tr><tr><td>Placed Object (62)</td><td>a placed object</td><td>Destructible, pickups, what breaking it sends.</td></tr><tr><td>Fan (75)</td><td>a placed object</td><td>Spins up and down, pushes with its wind.</td></tr><tr><td>Track Object (72 / 80)</td><td>a placed object</td><td>Moves on its track; 80 can be destroyed.</td></tr><tr><td>Hierarchy Object (76)</td><td>a placed hierarchy</td><td>An animated model (Invasion's dropship) and its sequences.</td></tr><tr><td>Enemy (69)</td><td>an enemy</td><td>Its mission (stand, hunt, patrol a path...).</td></tr><tr><td>Generator (79)</td><td>a generator</td><td>Its mission and path for what it makes.</td></tr><tr><td>Mission Objective (70)</td><td>a virtual object</td><td>An objective, its text, and what completing it changes.</td></tr><tr><td>Message (73)</td><td>a virtual object</td><td>A line of text when triggered (and a video, see below).</td></tr><tr><td>Volume of Death (77)</td><td>a virtual object</td><td>A box that kills what enters it.</td></tr><tr><td>Self Destruct (78)</td><td>a virtual object</td><td>The countdown, in seconds.</td></tr></tbody></table></div>
<p>Console (63) and Teleport (67) can be edited when a level already has them, but the game sets nothing up for them: they do nothing in AvP.</p>

#### Switches, doors and lifts: making things happen

<img src="images/switchform.png" alt="Strategy: a Binary Switch's view (opslev01 on Genshd1) with P, Switch Properties, open" width="1008">

A Binary Switch's view with its Switch Properties (P) open.
<ol><li value="1">The switch's view: its rest state, mode, off message and target.</li><li value="2">Switch Properties (P): the mode (timer, delays, wait, toggle), security, rest state and what switching off sends.</li><li value="3">The view's keys: E the target's request page, P properties, T change the target.</li></ol>

<ol><li>Give the door (or lift) its strategy. To start it locked, set it so in its view.</li>
<li>Give the switch its strategy (Binary, Linked or Multi). <kbd>T</kbd> then a click picks its <b>target</b> (<kbd>Ctrl</kbd> picks from a list).</li>
<li><kbd>E</kbd> opens the <b>target's request page</b>: what the switch tells it (open, close, toggle, lock, unlock: the choices depend on
the target's kind). A Multi Switch sets one per target.</li>
<li><kbd>P</kbd>: the switch's properties (timer, delays, wait, toggle, security, rest state, what switching off sends).</li></ol>
<p>Chains work too: a switch can target another switch or a Multi Switch, and a Mission Objective can be completed by a switch.</p>

#### Virtual objects

<p>Objects with no shape, for switches, messages, objectives and volumes: <b>Create Virtual Object</b> above, below, left, right, in front
of or behind the current object (0.6 m past its side). <b>Destroy Virtual Object</b> removes one.</p>

#### A video in your level

<p>The game already plays videos on screens in a level, no code needed: any texture whose name contains <code>FMVs</code> becomes a video
surface, and a <b>Message</b> strategy set to <i>Activate and Display</i> plays <code>FMVs\message&lt;N&gt;.smk</code> on them, where N is the
message's number. A switch targeting that message starts it. Videos must be Smacker (<code>.smk</code>) files; an mp4 can be converted
with RAD's Video Tools. Video screen objects are an object type in Object Placement.</p>
<details><summary><span>Every menu item and its state</span> <span><b>35</b> work · of 35</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Module flags</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Stability flags</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Find Object</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Find Errors</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Reset fan wind speed</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Help</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Object selection</td><td><span>Works</span></td></tr><tr><td></td><td>Save</td><td><span>Works</span></td></tr><tr><td></td><td>Copy Strategy</td><td><span>Works</span></td></tr><tr><td></td><td>Edit Strategy</td><td><span>Works</span></td></tr><tr><td></td><td>Assign Strategy</td><td><span>Works</span></td></tr><tr><td></td><td>Delete Strategy</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Here</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Above</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Below</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Left</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Right</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Front</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Behind</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Destroy Virtual Object</td><td><span>Works</span></td></tr><tr><td>Create Virtual Object</td><td>Delete Multiple Strategies</td><td><span>Works</span></td></tr><tr><td>Add Flag</td><td>Airduct</td><td><span>Works</span></td></tr><tr><td>Add Flag</td><td>Stair</td><td><span>Works</span></td></tr><tr><td>Add Flag</td><td>Sky Visible</td><td><span>Works</span></td></tr><tr><td>Add Flag</td><td>Fogged</td><td><span>Works</span></td></tr><tr><td>Remove Flag</td><td>Airduct</td><td><span>Works</span></td></tr><tr><td>Remove Flag</td><td>Stair</td><td><span>Works</span></td></tr><tr><td>Remove Flag</td><td>Sky Visible</td><td><span>Works</span></td></tr><tr><td>Remove Flag</td><td>Fogged</td><td><span>Works</span></td></tr><tr><td>View Flag</td><td>Airduct</td><td><span>Works</span></td></tr><tr><td>View Flag</td><td>Stair</td><td><span>Works</span></td></tr><tr><td>View Flag</td><td>Sky Visible</td><td><span>Works</span></td></tr><tr><td>View Flag</td><td>Fogged</td><td><span>Works</span></td></tr><tr><td>View Flag</td><td>Stop Flag View</td><td><span>Works</span></td></tr></tbody></table></div></details>

[Back to the contents](#contents)

---

## Object Placement

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe). Behaviour is traced from inteng's own code.

<p>Placing and editing objects: weapons and pickups, switches, NPCs, generators, sounds, particles, the player's start, placed models.</p>

#### The basics: pick an object, move it, turn it

> This part is written from test runs of this build (Windows, Direct3D 9) on the object <code>minigun0</code> in Stranded.
> Each menu row is shown lit in its menu, then what it does. The recipes after it are from the manual; they get the same pictures as their test runs are made.

<ol><li><b>Mode, Object Placement</b>, and fly to the object (here the minigun in Stranded).</li></ol>

<img src="images/op-before-pick.png" alt="Object Placement: the minigun on the floor, before the click" width="1008">

Before the click: nothing is selected.

<ol start="2"><li>Click the object. It is drawn red, the gizmo appears on it, and the panels name it.</li></ol>

<img src="images/op-picked.png" alt="Object Placement: the minigun after a click on it, drawn red, with the gizmo on it and its settings in the right panel" width="1008">

After a click on <code>minigun0</code>.
<ol><li value="1">The selected object is drawn red, with the gizmo on it: three arrows, three rings and a square at the centre.</li><li value="2">The left panel: its name, its scale and the module it is in.</li><li value="3">The right panel: what it is (a placed object, a weapon) and its settings.</li><li value="4">The status line says an object was picked, and how far away it is.</li></ol>

<ol start="3"><li>Drag an <b>arrow</b> to move it along that axis. Drag a <b>ring</b> to turn it about that axis, in steps of 15 degrees. Let go to keep the change; <kbd>Esc</kbd> while dragging puts it back.</li></ol>

<img src="images/op-gizmo.gif" alt="Object Placement: the minigun lifted 30 cm by the up arrow, slid 30 cm to the side, turned 30 degrees on two rings, then turned and moved back" width="1008">

The minigun lifted 30 cm with the up arrow, slid 30 cm to the side, turned 30 degrees on two rings, then put back. The status line says each move and turn as it is made.

<p><kbd>Ctrl</kbd>+<kbd>Z</kbd> takes the last move or turn back. Drag the square at the gizmo's centre and the object follows the surface under the pointer; let go to put it down there.</p>

#### Finding, editing and deleting an object

<ol><li><b>Object, Find</b>: every object of the level, by name.</li></ol>

<img src="images/op-find-menu.png" alt="The Object menu with Find lit" width="1008">

<img src="images/op-find.png" alt="Select Object: the level's objects listed by name" width="1008">

The <b>Select Object</b> list: pick a name to select that object. <kbd>Esc</kbd> closes the list.

<ol start="2"><li><b>Object, Edit</b>: the selected object's settings.</li></ol>

<img src="images/op-edit-menu.png" alt="The Object menu with Edit lit" width="1008">

<img src="images/op-edit.png" alt="The settings window of the minigun: its type, and its explosion setting" width="1008">

The settings of a weapon: what kind of object it is, which weapon, and its explosion setting. Other kinds of object show their own settings here. <b>OK</b> keeps the changes, <b>Cancel</b> drops them.

<ol start="3"><li><b>Object, Replace shape</b>: gives the selected object another shape.</li></ol>

<img src="images/op-replace-menu.png" alt="The Object menu with Replace shape lit" width="1008">

<img src="images/op-replace.png" alt="The Shape Chooser showing the minigun's shape, with its polygon and point counts" width="1008">

The Shape Chooser on the object's shape. <kbd>S</kbd> lists every shape the level holds, <kbd>Return</kbd> leaves with the shape shown, <kbd>Esc</kbd> leaves without changing anything.

<ol start="4"><li><b>Object, Delete</b>: takes the selected object out of the level.</li></ol>

<img src="images/op-delete-menu.png" alt="The Object menu with Delete lit" width="1008">

<img src="images/op-delete.png" alt="The same floor with the minigun gone, and Object deleted in the status line" width="1008">

The minigun is gone, and the status line says <b>Object deleted</b>.

#### Seeing the level better while you place

<ol><li><b>Misc, Show Polygon Counts</b>: paints each module by how many polygons it has.</li></ol>

<img src="images/op-polys-menu.png" alt="The Misc menu with Show Polygon Counts lit" width="1008">

<img src="images/op-polys.png" alt="The level painted green: every module here is under 1,200 polygons" width="1008">

Green is under 1,200 polygons, blue 1,200 and up, orange 1,500 and up, red 2,000 and up; white means no count. The status line gives the number of modules of each colour. Pick the row again to turn it off.

<ol start="2"><li><b>Misc, Toggle Split Screen</b>: the selected object from three more sides.</li></ol>

<img src="images/op-split-menu.png" alt="The Misc menu with Toggle Split Screen lit" width="1008">

<img src="images/op-split.png" alt="Four views: three looking at the minigun from 5 metres along each axis, and the main view at the bottom right" width="1008">

Three more views of the level, each 5 m from the selected object, back along one axis. The main view is the bottom right one. Pick the row again to go back to one view.

#### Snapping to a corner, and gravity

<ol><li><b>Misc, Snap To Vertex</b>: the selected object follows the pointer from corner to corner of the level; a left click puts it down on the corner shown.</li></ol>

<img src="images/op-snap.gif" alt="Object Placement: Snap To Vertex picked in the Misc menu, then the minigun following the pointer along the floor's corners until a click puts it down" width="1008">

While it follows the pointer the screen says: left button to snap to the vertex, <kbd>Shift</kbd> held to line it up with the polygon, <kbd>Esc</kbd> to cancel and put it back where it was.

<ol start="2"><li><b>Misc, Toggle Gravity</b>: an object that is off the ground falls and lands.</li></ol>

<img src="images/op-gravity.gif" alt="Object Placement: the minigun lifted with the gizmo's up arrow, Toggle Gravity picked in the Misc menu, and the minigun falling back to the floor" width="1008">

The minigun lifted 1 m with the gizmo, then <b>Toggle Gravity</b>: it falls back to the floor. Pick the row again to turn gravity off: while it is on, <kbd>F</kbd>, <kbd>E</kbd>, Edit and Delete do nothing.

#### Making an object from a shape

<ol><li><b>Create, With shape, Choose</b>: the shapes you can place.</li></ol>

<img src="images/op-choose-menu.png" alt="The Create menu with With shape open and Choose lit" width="1008">

<img src="images/op-choose.png" alt="The shape chooser: a grid of the game's shapes with their names" width="1008">

The chooser shows the shapes of the game's own shape files (20 here). A click selects one, a second click or <kbd>Return</kbd> places it, <kbd>Esc</kbd> leaves without placing anything.

#### Alternate locations

<p>An object can have more than one location. The <b>Alt Locations</b> menu adds one, steps through them and deletes the one shown; the status line counts them after each step.</p>

<ol><li><b>Alt Locations, Add new</b>.</li></ol>

<img src="images/op-altadd-menu.png" alt="The Alt Locations menu with Add new lit" width="1008">

<img src="images/op-altadd.png" alt="After Add new: the status line says 2 locations, the shown one is 2" width="1008">

The status line: <b>Location added: 2 locations, the shown one is 2</b>.

<ol start="2"><li><b>Alt Locations, Next</b> and <b>Prev</b> show the next and the one before.</li></ol>

<img src="images/op-altnext-menu.png" alt="The Alt Locations menu with Next lit" width="1008">

<img src="images/op-altnext.png" alt="After Next: 2 locations, the shown one is 1" width="1008">

<img src="images/op-altprev-menu.png" alt="The Alt Locations menu with Prev lit" width="1008">

<img src="images/op-altprev.png" alt="After Prev: 2 locations, the shown one is 2" width="1008">

After <b>Next</b> the shown one is 1; after <b>Prev</b> it is 2 again.

<ol start="3"><li><b>Alt Locations, Delete Current</b> takes the shown location away.</li></ol>

<img src="images/op-altdelete-menu.png" alt="The Alt Locations menu with Delete Current lit" width="1008">

<img src="images/op-altdelete.png" alt="After Delete Current: the status line says the location was deleted" width="1008">

#### Making an object follow a moving one: Set Parent (AvPx)

<ol><li>Select the object, right-click, <b>Set Parent (AvPx)...</b></li></ol>

<img src="images/op-setparent-menu.png" alt="The right-click menu with Set Parent (AvPx) lit" width="1008">

<img src="images/op-setparent.png" alt="Set Parent: the list of the level's track objects, with bunky0 marked as carrying riders" width="1008">

The list holds the level's track objects, the ones that move. Pick one in the list, or take the first row and pick it in the 3D view. Here <code>bunky0</code> is marked as already carrying riders.

#### Making a copy of an object

<p>For: a second object of the same kind and look, without choosing a shape: a copy of the one you have picked.</p>
<ol><li>Pick the object (here the minigun, red). <b>Create, With shape, Selected</b>.</li></ol>

<img src="images/op-copy-menu.png" alt="The Create menu with With shape open and Selected lit" width="1008">

<ol start="2"><li>A window asks for its name. Type it (here <code>tourcopy</code>) and press <kbd>Return</kbd>.</li></ol>

<img src="images/op-copy-name.png" alt="Name Object: tourcopy typed" width="1008">

Name Object, with the name typed.

<ol start="3"><li>The copy is made at the view and is the picked object. The status line says <b>Object tourcopy made at the view</b>, and Num Objects goes from 66 to 67.</li></ol>

<img src="images/op-copy-made.png" alt="The copy tourcopy picked, red with the gizmo, its panel naming tourcopy" width="1008">

The copy.
<ol><li value="1">The copy, red, with the gizmo.</li><li value="2">Its panel (right): <code>tourcopy</code>, Placed Object, Type of Object: Weapon, the same settings as the first.</li></ol>
<p>It is made at the view, so the camera is next to it. This picture is taken from the side where nothing is in front of the copy.</p>

#### The Create rows

<p>For: new things that are not a copy: a generator, a bad guy, a particle generator, a sound. Each row asks for a name first, then makes the thing at the view and picks it. The status line says what was made, and that <b>Object, Edit</b> changes it and <b>Object, Delete</b> takes it away.</p>

<p><b>AVP generator.</b></p>
<ol><li><b>Create, AVP generator</b>.</li></ol>

<img src="images/op-gen-menu.png" alt="The Create menu with AVP generator lit" width="1008">

<ol start="2"><li>Type a name (here <code>gen1</code>) and press <kbd>Return</kbd>.</li></ol>

<img src="images/op-gen-name.png" alt="Name Object: gen1 typed" width="1008">

Name Object, with the name typed.

<img src="images/op-gen-made.png" alt="The generator gen1: a red G with the gizmo, its name on the panel" width="1008">

The generator, made and picked.
<ol><li value="1">Its icon, the red G, with the gizmo.</li><li value="2">The panel names it: <code>gen1</code>.</li></ol>
<p>The status line: <b>AVP generator (gen1) made at the view and selected; Object &gt; Edit changes it, Object &gt; Delete takes it away</b>.</p>

<p><b>AVP Bad Guy.</b> <b>Create, AVP Bad Guy</b>, a name (<code>bad1</code>), <kbd>Return</kbd>. The status line: <b>AVP Bad Guy (bad1) made at the view and selected</b>, and its panel reads <b>Alien (bad1)</b>.</p>

<img src="images/op-bad-menu.png" alt="The Create menu with AVP Bad Guy lit" width="1008">

<img src="images/op-bad-name.png" alt="Name Object: bad1 typed" width="1008">

<p><b>Particle Generator.</b> <b>Create, Particle Generator</b>, a name (<code>part1</code>), <kbd>Return</kbd>. The status line: <b>Particle generator (part1) made at the view and selected</b>; its panel reads <b>Particle Generator, Type: Intermittent Sparks</b>.</p>

<img src="images/op-part-menu.png" alt="The Create menu with Particle Generator lit" width="1008">

<img src="images/op-part-name.png" alt="Name Object: part1 typed" width="1008">

<p><b>Sound.</b> <b>Create, Sound</b>, a name (<code>snd1</code>), <kbd>Return</kbd>.</p>

<img src="images/op-snd-menu.png" alt="The Create menu with Sound lit" width="1008">

<img src="images/op-snd-name.png" alt="Name Object: snd1 typed" width="1008">

<img src="images/op-snd-made.png" alt="The sound snd1: a red S-shaped marker with the gizmo, its panel naming snd1 with inner and outer radius" width="1008">

The sound, made and picked.
<ol><li value="1">Its marker, red, with the gizmo.</li><li value="2">The panel: <code>snd1</code>, with its inner radius 5 and outer radius 10.</li></ol>

<p>No picture is shown of the bad guy or the particle generator as made: each is made at the view, so the camera is inside it or next to it and the view is mostly its red marker. Step back, or fly it away with <kbd>F</kbd>, to see it, as in <i>Placing a generator</i>.</p>

#### Rescaling a shape

<p>For: making an object's shape bigger or smaller. <b>Object, Rescale</b> asks for the <b>new scale of the shape</b>, not for a factor to multiply by.</p>
<ol><li>Pick the object (here <code>bunky0</code>). <b>Object, Rescale</b>.</li></ol>

<img src="images/op-rescale-menu.png" alt="The Object menu with Rescale lit" width="1008">

<img src="images/op-rescale-window.png" alt="Rescale Shape: Type in the new scale of the shape, with OK, Cancel and Take scale from shape rif; the panel reads Object scale 1.000000" width="1008">

The window.
<ol><li value="1">The question: <b>Type in the new scale of the shape.</b> The panel behind it reads <b>Object scale 1.000000</b>.</li><li value="2"><b>Take scale from shape rif</b> takes the scale from the shape's own file.</li></ol>

<ol start="2"><li>Type <code>2</code> and press <kbd>Return</kbd>.</li></ol>

<img src="images/op-rescale-done.png" alt="After Rescale: the panel reads Object scale 2.000000 and the status line says every point of the shape is 2.000000 times what it was" width="1008">

After <kbd>Return</kbd>.
<ol><li value="1">The panel: <b>Object scale 2.000000</b>.</li><li value="2">The status line: <b>Rescaled: every point of the shape is 2.000000 times what it was (kept in the editor's bytes until Mode &gt; Save or Mode &gt; Exit)</b>.</li></ol>
<p>The hull is drawn at the same size on screen: the panel and the status words are what show the change.</p>

<ol start="3"><li>Rescale again: it asks the <b>new</b> scale, so the shape that is now at 2 asks again for a number, and <code>1</code> brings it back to its first size.</li></ol>

<img src="images/op-rescale-again.png" alt="Rescale Shape asked again, the panel reading Object scale 2.000000" width="1008">

Asked again, on the shape that is now at 2.

<img src="images/op-rescale-back.png" alt="After typing 1: the panel reads Object scale 1.000000 and the status line says every point of the shape is 0.500000 times what it was" width="1008">

Back to its size. The status line: <b>every point of the shape is 0.500000 times what it was</b> (half of what it had become).

<ul><li>If other objects use the same shape, Rescale changes nothing and says so: <i>"other objects use this shape too (inteng would rescale it once for each: not copied), so nothing was changed"</i>.</li></ul>

#### Alternate locations: group number and shown location

<p>For: objects that have more than one place. An object needs a second location first: <b>Alt Locations, Add new</b> (above).</p>
<ol><li><b>Alt Locations, Assign Group Number</b>: a window asks for the group number (0 means no group).</li></ol>

<img src="images/op-group-menu.png" alt="The Alt Locations menu with Assign Group Number lit" width="1008">

<img src="images/op-group-window.png" alt="Select alternate location group number (0 means no group)" width="1008">

The window.

<ol start="2"><li>Type <code>3</code> and press <kbd>Return</kbd>.</li></ol>

<img src="images/op-group-done.png" alt="After the group number: the panel reads Location group 3 and the status line says the group number is 3" width="1008">

After <kbd>Return</kbd>.
<ol><li value="1">The panel: <b>Location 1/2</b> and <b>Location group 3</b>.</li><li value="2">The status line: <b>Alt Locations: the group number is 3</b>.</li></ol>

<ol start="3"><li><b>Alt Locations, Change shown location (all objects)</b>: a window asks which location every object shows.</li></ol>

<img src="images/op-shown-menu.png" alt="The Alt Locations menu with Change shown location (all objects) lit" width="1008">

<img src="images/op-shown-window.png" alt="Select alternate location index for all objects" width="1008">

The window.

<ol start="4"><li>Type <code>2</code> and press <kbd>Return</kbd>.</li></ol>

<img src="images/op-shown-done.png" alt="After Return: the status line says 1 objects show their location 2" width="1008">

After <kbd>Return</kbd>. The status line: <b>Alt Locations: 1 objects show their location 2</b>. The panel now reads <b>Location 0/2</b>.

#### Tracks: edit, copy, paste

<p>For: an object that moves along a track (here <code>bunky0</code>, a track object), and giving another object the same track.</p>
<ol><li><b>Object, Edit Track</b>: Track Editing opens on the picked object's track. The status line: <b>Edit Track: section 1 of 5</b>. <b>Mode, Stop Track Edit</b> goes back to placing.</li></ol>

<img src="images/op-edittrack-menu.png" alt="The Object menu with Edit Track lit" width="1008">

<ol start="2"><li>With Track Editing open, right-click: <b>Play Track</b>. It moves <code>bunky0</code> along its 5 sections; the status line ends on <b>The track has reached its end (Stop track play goes back to editing it)</b>.</li></ol>

<img src="images/op-playtrack.gif" alt="Play Track: the pop-up with Play Track lit, then the green track object moves from the top of the pad out to the right and back, the camera standing still outside the bunker" width="1008">

Play Track on <code>bunky0</code>, from outside, slowed down about 2 times.
<ol><li value="1">The right-click list with <b>Play Track</b> lit: Edit Section End Position, Next Section, Previous Section, Add Section, Play Track, Properties, Sound, Start Sound, End Sound, Delete.</li><li value="2">The object that moves is drawn in green. It starts on the pad, goes out to the right of it and comes back, all in view.</li><li value="3">The status line (below this picture's frame) says <b>Play Track: the game's own track code moves the object along 5 sections</b>, and at the end <b>The track has reached its end (Stop track play goes back to editing it)</b>.</li></ol>

<ol start="3"><li><b>Object, Copy Track</b>: the picked object's track is copied. The status line says <b>Track copied</b>.</li></ol>

<img src="images/op-copytrack-menu.png" alt="The Object menu with Copy Track lit" width="1008">

<img src="images/op-copytrack-done.png" alt="After Copy Track: the status line says Track copied" width="1008">

After Copy Track.

<ol start="4"><li>Pick another object (here the minigun). <b>Object, Paste Track Relative</b>: it gets the copied track, turned and moved onto the object. <b>Paste Track Absolute</b> is the other row.</li></ol>

<img src="images/op-pastetrack-menu.png" alt="The Object menu with Paste Track Relative lit" width="1008">

<img src="images/op-pastetrack-done.png" alt="After Paste Track Relative: the minigun's panel reads Has Track and Track Edit, with the orange track lines at the gun" width="1008">

After Paste Track Relative.
<ol><li value="1">The panel: <b>Has Track</b> and <b>Track Edit</b>, <b>Section 0/5</b>.</li><li value="2">The track, in orange, starts at the gun.</li><li value="3">The status line: <b>Track pasted (relative: turned and moved onto the object): Edit Track: section 1 of 5</b>.</li></ol>

#### Lighting, the keys page, and saving

<ol><li><b>Misc, Lighting</b>: the placed objects are lit. Its status line says <b>Lighting: on (the placed objects are lit: by their baked colours, else by the level's lights)</b>. The level around them is shaded a little too. Pick it again to go back.</li></ol>

<img src="images/op-lighting-menu.png" alt="The Misc menu with Lighting lit" width="1008">

<img src="images/op-lighting-before.png" alt="Object Placement before Lighting: the minigun in its bay, the level at full brightness" width="1008">

Before.

<img src="images/op-lighting.png" alt="The same view after Misc, Lighting: the minigun lit, its metal darker; the level dimmer, most on the shadowed left" width="1008">

After <b>Misc, Lighting</b>: the minigun is lit by its baked colours or the level's lights, and the level is dimmer than before, most on the shadowed left (mean brightness 69.8 to 63.4). The whole level is shaded in its own light only on Light Sourcing and Strategy Data, not here.

<ol start="2"><li><b>Misc, Keys</b>: the placement keys on a page of their own. A click closes it.</li></ol>

<img src="images/op-keys-menu.png" alt="The Misc menu with Keys lit" width="1008">

<img src="images/op-keys.png" alt="The keys page: each placement key and what it does" width="1008">

<ol start="3"><li><b>Mode, Save</b>: writes the level. The status line names the file it wrote.</li></ol>

<img src="images/op-save-menu.png" alt="The Mode menu with Save lit" width="1008">

<img src="images/op-save.png" alt="After Save: the status line names the saved file" width="1008">

#### Placing a generator

<p>For: a place where aliens, marines or civilians keep coming from.</p>
<ol><li>Put the camera where it goes: it is made <b>at the camera</b>. <b>Mode, Object Placement</b> on the hub, <b>Create, AVP generator</b>,
type its name, <b>OK</b>.</li></ol>

<img src="images/gpname.png" alt="Create, AVP generator on Genshd1: the name first" width="1008">

The name first.
<ol><li value="1">Name Object: every Create asks for a name.</li></ol>

<p>No picture of the generator just made: it is made at the camera, so the view is inside its red icon. Step back, or fly it away with <kbd>F</kbd>, to see it.</p>
<ol start="2"><li><kbd>E</kbd> (<b>Object, Edit</b>): <b>Generator Settings</b>. Who it makes, how fast, Max NPCs, the modes and difficulties. <b>OK</b>,
then <b>Mode, Exit</b>.</li></ol>

<img src="images/gpsettings.png" alt="Edit: the generator's Generator Settings, filled in" width="1008">

Generator Settings, filled in.
<ol><li value="1">Who it makes: each weighting is that kind's share (here 5 Pulse Rifle marines to 7 aliens).</li><li value="2">How fast: the global times, or its own rate per minute and Max NPCs.</li><li value="3">Multiplayer start and modes; the difficulty levels it appears on (here not Medium).</li><li value="4">Starts inactive: off until a switch turns it on.</li></ol>

<ol start="3"><li><b>Mode, Strategy Data: Normal</b>. <b>Find Object</b> its name, right click in the view, <b>Assign Strategy, Generator</b>.</li></ol>

<img src="images/gpstrategy.png" alt="Strategy Data: the generator given its strategy" width="1008">

Its strategy: Generator.
<ol><li value="1">Its strategy, Generator, with its mission (Hunt, the default).</li></ol>

<ol start="4"><li>If it <b>starts inactive</b>, a switch turns it on: <b>Find Object</b> the switch, <kbd>E</kbd>, <kbd>T</kbd>, click the generator's G,
<kbd>Return</kbd> (see <a href="#strategy">Strategy</a>).</li></ol>

<img src="images/gpswitch.png" alt="A switch that starts it" width="1008">

The switch now targets the generator.
<ol><li value="1">The switch's targets: now the new generator too.</li><li value="2">Its keys: T picks a target in the view, E what it is told.</li></ol>

<ol start="5"><li><b>Mode, Exit</b>, then <a href="#saving">Save</a>.</li></ol>
<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>Click</kbd></td><td>Select the object nearest the pointer</td></tr><tr><td><kbd>Backspace</kbd></td><td>Deselect</td></tr><tr><td><kbd>E</kbd></td><td>Edit: the object's own window</td></tr><tr><td><kbd>F</kbd></td><td>Fly the object with the camera; F again puts it down</td></tr><tr><td><kbd>Tab</kbd></td><td>Strategy Data, and back</td></tr></tbody></table></div>

#### Good to know

<ul><li>Every Create makes the object at the camera, facing where you look.</li>
<li>In Strategy Data a generator is drawn as a <b>G</b>.</li>
<li>A weighting is a share, not a count: 5 marines to 7 aliens makes about 5 of every 12 a marine.</li></ul>

#### Differences from inteng

<ul><li>Generator Settings keeps <i>Use global generator times</i> and <i>Use own max npc setting</i> as you set them (inteng swapped the two on every
OK), and a rate of 0.29 stays 0.29 (inteng saved 0.28).</li></ul>

#### Placing the player's start

<p>For: where the game starts the player. A level needs one.</p>
<ol><li><b>Object Placement</b>, camera where the player starts, facing the way they should look. <b>Create, Player starting position</b>:
made at the camera, selected.</li></ol>

<img src="images/pstart.png" alt="Create, Player starting position" width="1008">

The player's start, made.
<ol><li value="1">Its lines: the new start and the module it is in.</li><li value="2">Made at the view and selected.</li></ol>

<ol start="2"><li><b>Object, Edit</b> changes it; <b>Object, Delete</b> takes it away. <b>Mode, Exit</b>, then Save.</li></ol>

#### Placing a weapon or pickup

<p>For: guns, ammo, armour, medikits, lights.</p>
<ol><li><b>Object Placement</b>, camera where it goes. Right click: <b>Create Weapon</b>, <b>Ammo</b>, <b>Light</b> or <b>Other</b>.</li></ol>
<div>

<img src="images/qcmenu.png" alt="Object Placement: the right button's lists" width="1008">

The right button.
<ol><li value="1">Create Weapon, Ammo, Light, Other.</li></ol>

<img src="images/qcweapons.png" alt="Create Weapon" width="1008">

Create Weapon.
<ol><li value="1">Pulse Rifle, Smartgun, Flame Thrower, Sadar, Grenade Launcher, Minigun, Pistol, Skeeter.</li></ol>

</div>
<ol start="2"><li>Pick one: it is made at the camera, selected (red), named after its shape (pulse1, pulse2...).</li></ol>

<img src="images/qcmade.png" alt="A pulse rifle made at the camera" width="1008">

Made at the camera.
<ol><li value="1">The pulse rifle, made at the camera and selected (red).</li><li value="2">Its object panel.</li><li value="3">Its name: the shape's, numbered.</li></ol>

<ol start="3"><li><kbd>F</kbd> flies it with the camera, <kbd>F</kbd> again puts it down. <b>Mode, Exit</b>, then Save.</li></ol>
<ul><li>With <b>Misc, Toggle Gravity</b> on, <kbd>F</kbd>, <kbd>E</kbd>, Edit and Delete do nothing: turn it off first.</li>
<li>A shape the level doesn't hold asks <i>... is not in this file. Would you like to have it imported?</i> <b>Yes</b> looks for its file.</li></ul>

#### Placing a model

<p>For: crates, lockers, furniture: any shape the level holds.</p>
<ol><li><b>Create, With shape, Choose</b>: the <b>Shape Chooser</b>, one shape alone. <kbd>,</kbd> / <kbd>.</kbd> previous / next.</li></ol>

<img src="images/scchooser.png" alt="Create, With shape, Choose: the Shape Chooser" width="1008">

The Shape Chooser.
<ol><li value="1">Polys, verts and the shape's name.</li><li value="2">S the list, Return take it, Escape leave.</li></ol>

<ol start="2"><li><kbd>S</kbd>: the list, pick one. <kbd>Return</kbd> takes it; type its name. It is made at the camera.</li></ol>

<img src="images/sclist.png" alt="S: every shape the level holds" width="1008">

The list.
<ol><li value="1">Pick one: it is shown alone.</li></ol>

<ol start="3"><li><kbd>E</kbd>: its own window (its type, a key...). <b>Mode, Exit</b>, then Save.</li></ol>
<ul><li><kbd>P</kbd> (<b>Create, With shape, Selected</b>): a copy of the selected object at the camera.</li>
<li><kbd>Escape</kbd> leaves the chooser with no shape.</li></ul>

#### Placing a sound

<p>For: a hum, a drip, an alarm: a sound in a place.</p>
<ol><li><b>Create, Sound</b>: at the camera, its name. <kbd>E</kbd>: <b>Sound Edit</b>: the sound (<b>Play</b> to hear it), inner and outer
range, volume, pitch, loop. <b>OK</b>.</li></ol>

<img src="images/sndedit.png" alt="Sound Edit" width="1008">

Sound Edit.
<ol><li value="1">The sound file, inner and outer range in metres, pitch, volume, Play, Playing at Start, Sound Loops.</li></ol>

<ol start="2"><li>Started by a switch: untick <b>Playing at Start</b>. In Strategy Data, the switch's <kbd>T</kbd>, click the sound's S, <kbd>Return</kbd>.
<b>Mode, Exit</b>, then Save.</li></ol>

<img src="images/sndtargets.png" alt="A switch that starts the sound" width="1008">

The switch starts the sound.
<ol><li value="1">The switch's targets: the sound too.</li></ol>

<ul><li>Placed sounds play in the view: each starts when made or edited, and stops beyond its outer range.</li></ul>

#### Placing a particle generator

<p>For: sparks, steam, smoke, flame.</p>
<ol><li><b>Create, Particle Generator</b>: at the camera, its name. <kbd>E</kbd>: <b>Particle generator properties</b>. <b>Type</b>: pick one.</li></ol>

<img src="images/ptypes.png" alt="Particle generator properties: Type" width="1008">

The types.
<ol><li value="1">Black smoke, Flame, Intermittent Sparks, Steam.</li></ol>

<ol start="2"><li>How often (seconds), how likely (%), how many, how fast (m/s), <b>Active</b>, a sound. <b>Ok</b>. <b>Mode, Exit</b>, then Save.</li></ol>

<img src="images/pfilled.png" alt="Particle generator properties, filled in" width="1008">

Steam, filled in.
<ol><li value="1">Type, its sound, Active, how often (s), how likely (%), how many, how fast (m/s).</li></ol>

<ul><li>Differences from inteng: 2.3 s and 1.15 m/s stay as typed (inteng saved 2.2 and 1.14).</li></ul>

#### Moving and fitting an object

<p>For: putting an object exactly where it goes.</p>
<ol><li>Click it (red). <kbd>F</kbd>: it flies. The movement keys move it, the camera stays (<kbd>R</kbd> ties the camera to it). <kbd>F</kbd> again puts it down.</li></ol>

<img src="images/mvfly.png" alt="F: the switch flying" width="1008">

Flying.
<ol><li value="1">The object, flying.</li><li value="2">Flying object, and Colliding (L).</li><li value="3">The keys: the movement keys move the object, R ties the camera to it, F lets it go.</li></ol>

<ol start="2"><li>Against a wall or floor: while it flies, <b>Misc, Move rel. to poly</b>, click a polygon, type a distance in metres: it sits that far
off the polygon, facing it.</li></ol>

<img src="images/mvrel.png" alt="Misc, Move rel. to poly" width="1008">

Move rel. to poly.
<ol><li value="1">Click the polygon, then type the distance.</li></ol>

<ol start="3"><li>On a corner: <kbd>V</kbd> (<b>Misc, Snap To Vertex</b>): it follows the pointer to the nearest vertex. Click to keep it;
<kbd>Shift</kbd> aligns it to the polygon; <kbd>Escape</kbd> puts it back.</li></ol>

<img src="images/mvsnap.png" alt="V: Snap To Vertex" width="1008">

Snap To Vertex.
<ol><li value="1">The switch on the window frame's nearest vertex.</li><li value="2">Click to keep, Shift aligns it to the polygon, Escape puts it back.</li></ol>

<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>F</kbd></td><td>Fly the selected object / put it down</td></tr><tr><td><kbd>Movement keys</kbd></td><td>Move the flying object</td></tr><tr><td><kbd>R</kbd></td><td>Tie the camera to the flying object</td></tr><tr><td><kbd>L</kbd></td><td>Collisions on / off while it flies</td></tr><tr><td><kbd>V</kbd></td><td>Snap To Vertex</td></tr><tr><td><kbd>Escape</kbd></td><td>Snap: put it back</td></tr></tbody></table></div>
<ul><li>Not flying, <b>Move rel. to poly</b> moves the camera instead.</li>
<li><b>Object, Rescale</b>: a placed shape's new scale, typed.</li>
<li>With <b>Misc, Toggle Gravity</b> on, <kbd>F</kbd>, <kbd>E</kbd>, Edit and Delete do nothing.</li>
<li>An object with a track: after moving it, <kbd>Shift</kbd>+<kbd>T</kbd> brings its track along (see <a href="#track-editing">Track Editing</a>).</li></ul>

#### A fan or a moving object

<p>For: a turning fan, or an object that runs on a track and sets things off along it.</p>
<ol><li><b>Object Placement</b>: <b>Find</b> a fan (or moving object) of the level, camera where the new one goes, <kbd>P</kbd>: a copy,
its track with it. <b>Mode, Exit</b>.</li>
<li><b>Strategy Data</b>: <b>Find Object</b> it, right click, <b>Assign Strategy, Fan</b> (or <b>Track Object</b>).</li></ol>

<img src="images/fankinds.png" alt="Assign Strategy on a placed object" width="1008">

A placed object's kinds.
<ol><li value="1">Platform Lift, Multi Switch, Linked Switch, Track Object, Track Object (Destructable), Fan, Placed Object.</li></ol>

<ol start="3"><li>A fan: click each line to change it: speed up time, slow down time, wind strength.</li></ol>

<img src="images/fanview.png" alt="The Fan's page" width="1008">

The Fan.
<ol><li value="1">Speed up time, slow down time, wind strength: click a line to change it.</li></ol>

<ol start="4"><li>A Track Object: <kbd>P</kbd> adds a track point. On the point: its target, which way the object must be going, and
(<kbd>E</kbd>) what the target is told.</li></ol>

<img src="images/trkpoint.png" alt="A Track Object's page" width="1008">

A track point with a target.
<ol><li value="1">Point effects: at track point 0, one target is told.</li><li value="2">P: a new track point; E: what its target is told.</li></ol>

<ol start="5"><li>A switch to start it, as for a door: <kbd>T</kbd>, click it, <kbd>Return</kbd>. <b>Mode, Exit</b>, then Save.</li></ol>

<img src="images/fanpick.png" alt="A switch's T: the fan picked" width="1008">

The fan, picked by a switch.
<ol><li value="1">The fan, red: picked as the switch's target.</li></ol>

<ul><li><kbd>P</kbd> copies the whole object, strategy and track too, when its shape has no outside file.</li></ul>

#### Setting a room's echo

<p>For: the game's reverb in each room: a hangar booms, a vent is tight.</p>
<ol><li><b>Object Placement, Mode, Acoustic Mode</b>. Click a room: it turns red; its name, type and reverb show top left.</li>
<li><b>Module, Acoustic type</b> (Concert Hall, Hangar, Arena...), pick one. <b>Module, Reverb</b>: type a number.</li></ol>

<img src="images/acoustic.png" alt="Acoustic Mode: a room given Concert Hall" width="1008">

A room given Concert Hall.
<ol><li value="1">The level's default type and reverb, then the room under the pointer: its name, Type, Reverb.</li><li value="2">The picked room (red).</li></ol>

<ol start="3"><li><b>Default, Acoustic type</b> and <b>Reverb</b>: the level's own, for every room left on Default. <b>Mode, Exit</b>, then Save.</li></ol>
<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>Click</kbd></td><td>Pick a room (red); Module sets every picked one</td></tr><tr><td><kbd>Shift+click</kbd></td><td>Let a room go</td></tr><tr><td><kbd>L</kbd></td><td>Let every room go</td></tr></tbody></table></div>

#### Placing

<ul><li>Every <b>Create</b> asks <i>Name Object</i> first. Ready-made lists make weapons, ammo, lights and pickups at the view.</li>
<li><b>Create, With shape</b>: the <b>Shape Chooser</b> lists the level's shapes; <kbd>Return</kbd> takes one, <kbd>Esc</kbd> leaves.</li>
<li><b>Create AVP generator, Bad Guy, Player start, Sound, Particle Generator, Light (Bulb / Simple / Mine)</b>: made at the view.</li>
<li><b>Find</b> is inteng's Select Object list; <b>Duplicate</b> as inteng; <b>Delete</b>.</li></ul>

#### Moving

<p>See <i>Moving and fitting an object</i> above. Also <b>Replace shape</b>, and <b>Misc, Toggle Split Screen</b>: the object from three sides.</p>

#### Editing: inteng's own windows

<ul><li><b>Generator Settings</b>: who it makes (weightings), how fast (global times or its own rates, Max NPCs), multiplayer and difficulty.</li>
<li><b>Sound Edit</b>: the sound from the game's own sound list (Play to hear it), its inner and outer range, volume and flags. Placed sounds
play in the view: each starts when made or edited, and stops beyond its outer range.</li>
<li><b>Edit object properties</b> for an enemy (its type and that type's own fields) and <b>Particle generator properties</b>
<span>next build</span>.</li>
<li>A simple object's type includes <b>Video Screen</b> (see Strategy, <a href="#strategy">A video in your level</a>).</li></ul>

#### Alternate locations and tracks

<p><b>Alternate locations</b>: Add new, Delete Current, Assign Group Number, Next, Prev, Change shown location. <b>Edit Track</b> opens
Track Editing; <b>Copy / Paste Track</b>.</p>
<details><summary><span>Every menu item and its state</span> <span><b>56</b> work · <b>2</b> not built yet · 3 did nothing in inteng · of 61</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Exit</td><td><span>Not built yet</span></td></tr><tr><td>Mode</td><td>Save</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Acoustic Mode</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Find</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Delete</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Edit</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Rescale</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Move relative</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Replace shape</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Edit Track</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Copy Track</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Paste Track Relative</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Paste Track Absolute</td><td><span>Works</span></td></tr><tr><td>Create</td><td>With shape</td><td><span>Not built yet</span></td></tr><tr><td>Create</td><td>Choose</td><td><span>Works</span></td></tr><tr><td>Create</td><td>Selected</td><td><span>Works</span></td></tr><tr><td>Create</td><td>AVP generator</td><td><span>Works</span></td></tr><tr><td>Create</td><td>AVP Bad Guy</td><td><span>Works</span></td></tr><tr><td>Create</td><td>Player starting position</td><td><span>Works</span></td></tr><tr><td>Create</td><td>Sound</td><td><span>Works</span></td></tr><tr><td>Create</td><td>Particle Generator</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Add new</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Delete Current</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Assign Group Number</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Next</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Prev</td><td><span>Works</span></td></tr><tr><td>Alt Locations</td><td>Change shown location (all objects)</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Keys</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Move rel. to poly</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Snap To Vertex</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Lighting</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Toggle Split Screen</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Toggle Gravity</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Show Polygon Counts</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit without shape</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit with shape</td><td><span>Works</span></td></tr><tr><td>Show</td><td>All Shapes</td><td><span>Did nothing in inteng either</span></td></tr><tr><td>Show</td><td>Sprites</td><td><span>Did nothing in inteng either</span></td></tr><tr><td>Show</td><td>Dynamic Objects</td><td><span>Did nothing in inteng either</span></td></tr><tr><td>Create Weapon</td><td>Pulse Rifle</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Smartgun</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Flame Thrower</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Sadar</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Grenade Launcher</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Minigun</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Pistol</td><td><span>Works</span></td></tr><tr><td>Create Weapon</td><td>Skeeter</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Pulse Rifle</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Pulse Rifle Grenade</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Smartgun</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Flame Thrower</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Sadar</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Grenade Launcher</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Minigun</td><td><span>Works</span></td></tr><tr><td>Create Ammo</td><td>Speargun</td><td><span>Works</span></td></tr><tr><td>Create Light</td><td>Bulb</td><td><span>Works</span></td></tr><tr><td>Create Light</td><td>Simple</td><td><span>Works</span></td></tr><tr><td>Create Light</td><td>Mine</td><td><span>Works</span></td></tr><tr><td>Create Other</td><td>Armour (small)</td><td><span>Works</span></td></tr><tr><td>Create Other</td><td>Stimpack</td><td><span>Works</span></td></tr><tr><td>Create Other</td><td>Predator Field Charge</td><td><span>Works</span></td></tr></tbody></table></div></details>

[Back to the contents](#contents)

---

## Light Sourcing

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe). Behaviour is traced from inteng's own code.

<p>Lighting the level: the editor works out every vertex's light with <b>inteng's own calculation</b>, shadows included; on the stock levels
it gives back the light values the levels store.</p>

> Written from a test run of this build (Windows, Direct3D 9) on Stranded, on its light <code>light_5</code>. Each menu row is shown lit in its menu, then what it does. Everything here is what the editor shows; none of it was played in the game.

<p>Light Sourcing: where a level's lights are, what each one does, and the light the level keeps. You can pick a light, read and change what it does, fly it to another place, switch lights off and on, close and open the doors the lights are saved with, and save the level's light for the game.</p>

#### Picking a light

<p>For: any change to a light starts with picking it. Go in from the first screen with <b>Mode, Light Sourcing</b>: the view is then lit by the level's lights.</p>
<ol><li>Put the camera where the light can be seen (here it is the small marker in the middle of the picture).</li></ol>

<img src="images/ls-scene.png" alt="Light Sourcing: a light's marker, a small olive and blue shape, on the ground beside the landed ship" width="1008">

A light, before it is picked.
<ol><li value="1">The light's marker.</li><li value="2">Top left: the view distance and the ambience.</li></ol>

<ol start="2"><li><b>Select, Light</b>.</li></ol>

<img src="images/ls-select-light-menu.png" alt="The Select menu with Light lit" width="1008">

<img src="images/ls-select-light.png" alt="After Select, Light: the status line says a click on the view picks a light" width="1008">

The status line: <b>A click on the view picks a light</b>.

<ol start="3"><li>Click the light. Its marker turns red, a gizmo shows on it, and its numbers are written top left.</li></ol>

<img src="images/ls-picked.png" alt="A light picked: the marker red with the gizmo, and its Brightness, Range, Spread and the rest written top left" width="1008">

The light picked.
<ol><li value="1">The marker, red, with the gizmo.</li><li value="2">What the light does, in two columns: Brightness, Range, Atten, Omni, Red, Blue, Specular, Light saved; Spread, Shadows, Spread Atten, Runtime, Green, No PreLight.</li><li value="3">The status line: <b>Picked: light 5, its marker under the pointer</b>.</li></ol>
<p>The ground is darker than in the first picture: while a light is picked, the view is lit without it.</p>

#### Moving a light

<p>For: putting a picked light somewhere else.</p>
<ol><li>With the light picked, press <kbd>L</kbd>: the light flies with the camera. Move the camera; press <kbd>L</kbd> again to put the light down where the camera is.</li></ol>

The status line says <b>Fly light off: light 5 stays where the camera put it</b>. The gizmo and the numbers are on the picked light as in the picture above. There is no picture of the light at its new place: in the run the marker is not seen there, so the words are the proof.

#### Changing what a light does

<p>For: its spread, brightness and the other numbers.</p>
<ol><li>With the light picked, <kbd>&lt;</kbd> and <kbd>&gt;</kbd> choose the number to change (the status line names it and its value); <kbd>+</kbd> and <kbd>-</kbd> change it. Here <kbd>&gt;</kbd> chose the Spread and <kbd>-</kbd> was pressed 20 times.</li></ol>

<img src="images/ls-spread.png" alt="Spread changed: the Spread value now reads 151.35 deg" width="1008">

Spread changed.
<ol><li value="1">The number changed: <b>Spread: 59.24 deg</b>.</li></ol>

<ol start="2"><li>Press <kbd>U</kbd> when the light is right: it clears the light's "changed" mark so the editor stops recalculating it every frame (the keys page below says so).</li></ol>

<img src="images/ls-updated.png" alt="After U: the status line says the light was updated" width="1008">

The status line: <b>Light 5 updated</b>.

#### The view follows the light you change

<p>For: seeing what a light does. Light Sourcing lights the level's view from its lights as they are now, so a change to a light shows at once. Start from the first screen: <b>Mode, Light Sourcing</b> (the view is then lit; the editor turns the lit view on as the screen opens).</p>
<ol><li><b>Select, Light</b>, then click a light's marker. Here <code>light_5</code>, the one beside the landed ship: a blue light, 48.59% bright, range 38.20 m.</li></ol>

<img src="images/lx-lit-before.png" alt="Light Sourcing: the landed ship and the ground lit blue by light_5, its marker in front" width="1008">

Before: the ground and the ship are lit blue by this light.

<img src="images/lx-select-light-menu.png" alt="The Select menu with Light lit" width="1008">

<img src="images/lx-lit-picked.png" alt="light_5 picked: its marker red with a gizmo, its numbers top left, and the ground darker" width="1008">

After the click.
<ol><li value="1">The marker, red, with the gizmo; its numbers top left (Brightness, Range, Red, Green, Blue and the rest).</li><li value="2">The ground is darker than before: <b>while a light is picked, the view is lit without it</b>. Let it go (below) and it counts again.</li></ol>

<ol start="2"><li>Change its colour: <kbd>&lt;</kbd> and <kbd>&gt;</kbd> choose the number, <kbd>+</kbd> and <kbd>-</kbd> change it (hold to keep changing). Here Red is raised to 255, then Green and Blue lowered to 0.</li></ol>

<img src="images/lx-lit-colour-set.png" alt="The numbers read Red 255, Green 0, Blue 0; the ground is still dark: the light is picked" width="1008">

The numbers changed; the light is still picked, so the view does not use it yet.

<ol start="3"><li>Let the light go: click empty ground. The view is lit again with the light as it is now: the ground that was blue is red.</li></ol>

<img src="images/lx-lit-colour-after.png" alt="The ground is lit red where it was blue; another light, picked by the click, shows its marker top left" width="1008">

After.
<ol><li value="1">The ground in front is lit red by the changed light; before, it was blue.</li><li value="2">The click picked another light (the status line says <b>Picked: light 78 of 104</b>; its marker is top left); its own light is left out while it is picked.</li></ol>

<ol start="4"><li><b>Shift</b> and <kbd>+</kbd> or <kbd>-</kbd> change the ambience, the light every point of the level gets: <b>Ambience: 58%</b> lights the dark ground brown.</li></ol>

<img src="images/lx-amb-after.png" alt="The same view with the ambience at 58%: the ground is a bright brown, the ship lit" width="1008">

Ambience 58%. Compare the first picture of this part: the status line says <b>Ambience: 58%</b>.

<p>The view starts as the level's own light, and a change to a light, a colour, a brightness, a range or the ambience is in the next frame. Nothing is saved in the level until <b>Mode, Save Intensities for Game</b> (or for Tools): see <i>Saving the level's light</i>.</p>

#### Flying a light to another place

<p>For: putting a light somewhere else. The light rides with the camera while <kbd>L</kbd> is on, and is put down where the camera is.</p>
<ol><li>Pick the light (<b>Select, Light</b>, click it). Press <kbd>L</kbd>: the status line says <b>Fly light on: light 5 follows the camera (L again puts it down)</b>.</li></ol>

<img src="images/lx-fly-before.png" alt="light_5's marker in the ground in front of the ship, the ground lit blue" width="1008">

The light before: its marker is in front of the ship.

<img src="images/lx-fly-riding.png" alt="L pressed: the light's marker is gone from the view and its numbers are shown" width="1008">

<kbd>L</kbd> pressed. The light rides with the camera, so its marker is not in the view; the ground it lit is dark.

<ol start="2"><li>Move the camera. Here it moves 3 m to the right, looking the same way.</li></ol>

<img src="images/lx-fly-aside.png" alt="The view from 3 m to the right, the same ship; no marker" width="1008">

<ol start="3"><li>Press <kbd>L</kbd> again: the light is put down where the camera is. <b>Fly light off: light 5 stays where the camera put it</b>.</li></ol>

<img src="images/lx-fly-down.png" alt="After L again: the gizmo of the picked light sits in front of the ship, near the camera" width="1008">

The light, put down at the camera: its gizmo, near the bottom of the view.

<ol start="4"><li>Move the camera back where it was: the light is at its new place, lower in the view, nearer the camera than where it was.</li></ol>

<img src="images/lx-fly-after.png" alt="The camera back in its first place: the gizmo of light 5 is lower in the view than where its marker was, on the ground in front of the ship" width="1008">

The light at its new place (compare the first picture of this part).

#### Saving the level's light

<p>For: the light the game uses. The Save rows do not save the lights' places: they save the brightness of each shape's corners for the lights that were updated (<kbd>U</kbd>). Do it last, before the level goes into the game.</p>
<ol><li>The view before the save, on the same view as the first picture.</li></ol>

<img src="images/ls-save-before.png" alt="The view before Save Intensities, the same view as the first picture" width="1008">

The view before saving.

<ol start="2"><li><b>Mode, Save Intensities for Game</b>.</li></ol>

<img src="images/ls-save-game-menu.png" alt="The Mode menu with Save Intensities for Game lit" width="1008">

<img src="images/ls-save-game.png" alt="After Save Intensities for Game: the status line counts the modules and vertices saved" width="1008">

The status line: <b>Intensities saved for the game (doors open): 63 modules, 2867 vertices, 0 lights off, 1 placed lights that follow a parent (AvPx) left out; Mode &gt; Exit writes it to a file</b>.
<ol><li value="1">The count: modules, vertices, lights that were off, and placed lights that follow a parent (AvPx) that were left out.</li><li value="2">Nothing is written to a file until <b>Mode, Exit</b>.</li></ol>
<p>The view looks the same before and after the save: it is already lit from the lights as they stand, and the save writes those same numbers into the level. The status words are the proof. A light that was switched off when the save ran is counted in them: <b>Light 5 is on</b> ends the step that switches it off, saves, and switches it on again; its save said <b>Intensities saved for the game (doors open): 63 modules, 2867 vertices, 1 lights off, 1 placed lights that follow a parent (AvPx) left out; Mode &gt; Exit writes it to a file</b>.</p>

<ol start="3"><li><b>Mode, Save Intensities for Tools</b> is the other Save row; its status line has the same words, with "for the tools".</li></ol>

<img src="images/ls-save-tools-menu.png" alt="The Mode menu with Save Intensities for Tools lit" width="1008">

<img src="images/ls-save-tools.png" alt="After Save Intensities for Tools: the status line counts the modules and vertices saved" width="1008">

The status line: <b>Intensities saved for the tools (doors open): 63 modules, 2867 vertices, 0 lights off, 1 placed lights that follow a parent (AvPx) left out; Mode &gt; Exit writes it to a file</b>.

<p>These are the steps of a light's life: pick, move, change, save. The rest of the screen follows.</p>

#### Switching lights off and on

<p>For: seeing the level with a light off, or all of them on again.</p>
<ol><li>With a light picked, <b>Lights, Toggle on/off</b>. The panel says <b>Light Turned Off</b>.</li></ol>

<img src="images/ls-toggle-menu.png" alt="The Lights menu with Toggle on/off lit" width="1008">

<img src="images/ls-toggle.png" alt="After Toggle on/off: the status line says light 5 is off" width="1008">

The status line: <b>Light 5 is off</b>.
<p>With the light still picked, the view does not change: it is lit without the picked light already. Let the light go (click empty ground) and the ground it lit goes dark.</p>

<ol start="2"><li><b>Lights, Switch all on</b> puts every light back on.</li></ol>

<img src="images/ls-switchall-menu.png" alt="The Lights menu with Switch all on lit" width="1008">

<img src="images/ls-switchall.png" alt="After Switch all on: the status line says every light is on" width="1008">

The status line: <b>Every light is on</b>.

#### Hiding the lights' markers

<p>For: a view without the markers.</p>
<ol><li><b>Lights, Hide All</b>.</li></ol>

<img src="images/ls-hideall-menu.png" alt="The Lights menu with Hide All lit" width="1008">

<img src="images/ls-hideall.png" alt="After Hide All: the marker is gone from the view, the status line says all lights are hidden" width="1008">

The marker is gone. The status line: <b>105 lights hidden</b>.

<ol start="2"><li><b>Lights, Unhide All</b> brings them back.</li></ol>

<img src="images/ls-unhideall-menu.png" alt="The Lights menu with Unhide All lit" width="1008">

<img src="images/ls-unhideall.png" alt="After Unhide All: the marker is back, the status line says the lights are shown" width="1008">

The status line: <b>105 lights shown</b>.

#### Closing and opening the doors

<p>For: lighting the level with its doors shut, or open. The saved light counts the doors as they are drawn.</p>
<ol><li><b>Doors, Close</b>.</li></ol>

<img src="images/ls-doors-close-menu.png" alt="The Doors menu with Close lit" width="1008">

<img src="images/ls-doors-close.png" alt="After Close: the status line says the doors are drawn shut" width="1008">

The status line: <b>Doors closed: the doors are drawn shut and Save Intensities lights them so</b>. No door is in this view: the words are the proof.

<ol start="2"><li><b>Doors, Open</b>.</li></ol>

<img src="images/ls-doors-open-menu.png" alt="The Doors menu with Open lit" width="1008">

<img src="images/ls-doors-open.png" alt="After Open: the status line says the doors are drawn open" width="1008">

The status line: <b>Doors open: the doors are drawn open and Save Intensities lights them so</b>.

#### Picking a module and smoothing its edges

<p>For: the shading of a module's corners. Stand inside the module: from outside, a module's faces are not drawn and the view shows the sky through them.</p>
<ol><li><b>Select, Object</b>, then click the wall: the module is picked.</li></ol>

<img src="images/lx-soft-room.png" alt="Inside a room of Stranded: girders, a window onto the rock outside" width="1008">

The view from inside the room at the level's start.

<img src="images/lx-select-object-menu.png" alt="The Select menu with Object lit" width="1008">

<img src="images/lx-soft-picked.png" alt="After the click: the module grd4's flags are listed on the right and its gizmo is at the wall" width="1008">

The module picked. The status line: <b>Picked: grd4</b>. The module's flags are listed on the right.

<ol start="2"><li><b>Edge, Soft</b> (a one-row title of the bar: click it): a window asks for the largest angle between two faces that is still shaded smooth (flat is 0). Type <code>120</code> and press <kbd>Return</kbd>.</li></ol>

<img src="images/lx-soft-window.png" alt="Type in the maximum angle for soft edges (flat is 0), with an empty box, Ok and Cancel" width="1008">

The window.

<img src="images/lx-soft-done.png" alt="After Return: the status line says soft edges at 120 degrees, 28 points have a new normal" width="1008">

The status line: <b>Soft edges at 120 degrees: 28 points have a new normal, the view is lit again (kept in the editor's bytes until Mode &gt; Exit)</b>. The picture hardly changes: only 28 points of the module got a new normal, so the words are the proof.
<p>A placed object's shape (a weapon, a tree) is refused: <i>this shape is one inteng leaves alone (its header flag 0x1000)</i> (from the editor's code; not shown in this run).</p>

#### Help

<ol><li><b>Help, General</b>: the old editor's key pages, one after the other; a click goes on to the next.</li></ol>

<img src="images/ls-help-1.png" alt="Help for Light Sourcing: General keys" width="1008">

The first page; a click goes on to the second. The keys are in the table below.

<img src="images/ls-help-2.png" alt="Help for Light Sourcing: Light states, and what the Save rows save" width="1008">

The second page.

#### Screenshot and the sky

<p><b>Screenshot, Screenshot</b> and <b>AvPx Sky Map, Play the sky...</b> are rows on the bar itself, not in a menu. They are in the table of every item below; this page has no picture of them: in the test run the bar showed no lit row for them, and nothing in a still shows what they did.</p>

#### Leaving

<ol><li><b>Mode, Exit</b> goes back to the first screen. The status line says <b>Camera position saved</b>.</li></ol>

<img src="images/ls-exit-menu.png" alt="The Mode menu with Exit lit" width="1008">

<img src="images/ls-exit.png" alt="The first screen: the level as lines" width="1008">

The first screen.

<table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody>
<tr><td colspan="2">Help for Light Sourcing</td></tr>
<tr><td colspan="2">General keys</td></tr>
<tr><td><kbd>B</kbd></td><td>Turn headlight on and off</td></tr>
<tr><td><kbd>S</kbd></td><td>Switch selected light on</td></tr>
<tr><td><kbd>X</kbd></td><td>Switch selected light off</td></tr>
<tr><td><kbd>D</kbd></td><td>Drop light at current position</td></tr>
<tr><td><kbd>V</kbd></td><td>Paste copied light at current position</td></tr>
<tr><td colspan="2">Use the mouse to select a light, then</td></tr>
<tr><td><kbd>R</kbd></td><td>Remove light</td></tr>
<tr><td><kbd>L</kbd></td><td>Fly light on / off</td></tr>
<tr><td><kbd>&lt;,&gt;</kbd></td><td>Select light attribute to change</td></tr>
<tr><td><kbd>+,-</kbd></td><td>Change light attribute</td></tr>
<tr><td><kbd>C</kbd></td><td>Copy Light</td></tr>
<tr><td><kbd>O</kbd></td><td>Copy clipboard light's data over selected light</td></tr>
<tr><td><kbd>I</kbd></td><td>Toggle Selected lights visibility</td></tr>
<tr><td><kbd>U</kbd></td><td>Update intensities in light - Stops the light rotating, see below</td></tr>
<tr><td><kbd>T</kbd></td><td>Toggle between up/down colour  (Placed object lights)</td></tr>
<tr><td><kbd>P</kbd></td><td>Edit light properties (Placed object lights).</td></tr>
<tr><td colspan="2">Help for Light Sourcing</td></tr>
<tr><td colspan="2">Light states</td></tr>
<tr><td><kbd>Flashing</kbd></td><td>This light is currently selected</td></tr>
<tr><td><kbd>Rotating</kbd></td><td>The light effect of this light is calculated per frame (slower).  A light</td></tr>
<tr><td colspan="2">will revert to this state when it is changed in any way. Key U should be pressed</td></tr>
<tr><td colspan="2">after changes have been made to a light.</td></tr>
<tr><td colspan="2">The Save option in the menu does not save the light positions, it saves the vertex</td></tr>
<tr><td colspan="2">intensities for each shape.  This will only save the lighting for the lights that</td></tr>
<tr><td colspan="2">have had their intensities updated (press U).  It only needs to be done at the end</td></tr>
<tr><td colspan="2">before the RIF is put in the game.</td></tr>
</tbody></table>

#### Configuring a light

<p>For: a light's brightness, range, spread and colour, then the level lit with it.</p>
<ol><li><b>Mode, Light sourcing</b> on the hub. Click a light's marker: it turns red, and its values show.</li></ol>

<img src="images/lspick.png" alt="Light Sourcing on Genshd1: a light picked" width="1008">

A light picked.
<ol><li value="1">The picked light's marker, red.</li><li value="2">Its values in inteng's units: brightness %, range in metres, spread in degrees, colour, flags.</li><li value="3">Which light it is.</li></ol>

<ol start="2"><li><kbd>&lt;</kbd> / <kbd>&gt;</kbd> choose a value, <kbd>+</kbd> / <kbd>-</kbd> change it (hold to keep changing).</li></ol>

<img src="images/lsspread.png" alt="The spread made larger" width="1008">

Spread chosen and made larger.
<ol><li value="1">The chosen value (Spread), changed with + held.</li></ol>

<ol start="3"><li>More lights: <kbd>C</kbd> copies the picked light, <kbd>V</kbd> pastes it at the camera, <kbd>D</kbd> drops a new one there.
<kbd>L</kbd> flies the picked light with the camera; <kbd>L</kbd> again puts it down.</li></ol>

<img src="images/lspaste.png" alt="A copy pasted at the camera" width="1008">

The copy, pasted at the camera.
<ol><li value="1">The new light, at the camera, with the copied light's values.</li><li value="2">Its number.</li></ol>

<ol start="4"><li>A <b>placed lamp</b> (an object with a light) is picked the same way. <kbd>T</kbd> turns the colour keys to its second (down) colour;
<kbd>P</kbd> opens its <b>Light properties</b>.</li></ol>
<div>

<img src="images/lsplaced.png" alt="A placed lamp picked (yardlight01)" width="1008">

A placed lamp picked.
<ol><li value="1">A placed lamp: an object that is also a light.</li><li value="2">Its object panel.</li></ol>

<img src="images/lsprops.png" alt="Light properties (P) of a placed lamp" width="1008">

Its Light properties (P).
<ol><li value="1">Fade and timer times in milliseconds, how it switches (standard, fade, flicker), its type (standard, strobe, flicker), Start on.</li></ol>

</div>
<ol start="5"><li><kbd>U</kbd> on each changed light. <b>Mode, Save Intensities for Game</b> lights every vertex with your lights (the status line reads
<i>Intensities saved for the game</i>). <b>Mode, Exit</b>, then <a href="#saving">Save</a>.</li></ol>
<p>No picture for step 5: the view does not change, only the status line.</p>
<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>Click</kbd></td><td>Pick a light or a placed lamp</td></tr><tr><td><kbd>&lt; / &gt;</kbd></td><td>Choose the value to change</td></tr><tr><td><kbd>+ / -</kbd></td><td>Change it</td></tr><tr><td><kbd>C / V</kbd></td><td>Copy the picked light / paste it at the camera</td></tr><tr><td><kbd>O</kbd></td><td>Copy the clipboard light's values over the picked light</td></tr><tr><td><kbd>D</kbd></td><td>Drop a new light at the camera</td></tr><tr><td><kbd>R</kbd></td><td>Remove the picked light</td></tr><tr><td><kbd>L</kbd></td><td>Fly the picked light / put it down</td></tr><tr><td><kbd>S / X</kbd></td><td>Switch the picked light on / off</td></tr><tr><td><kbd>I</kbd></td><td>Hide / show the picked light</td></tr><tr><td><kbd>U</kbd></td><td>Update the light (it stops spinning)</td></tr><tr><td><kbd>T</kbd></td><td>Placed lamp: up / down colour</td></tr><tr><td><kbd>P</kbd></td><td>Placed lamp: Light properties</td></tr><tr><td><kbd>B</kbd></td><td>Headlight on / off</td></tr></tbody></table></div>

#### Good to know

<ul><li>A changed light <b>spins</b>: it is lit every frame (slower) until <kbd>U</kbd>, as inteng.</li>
<li><b>Toggle on/off</b> and <b>Switch all on</b> only change which lights count; they write nothing to the level.</li>
<li>A click that finds no light keeps the one picked before.</li>
<li>The markers are inteng's own, read from your <code>inteng.exe</code> in Tools; without it they are grey, and the status line says why.</li>
<li>Lights can also be placed from <b>Object Placement, Create, Light</b>.</li></ul>

#### Differences from inteng

<ul><li>A placed lamp's Spread is its own (inteng showed the headlight's 87.89 deg for every lamp, and a change went nowhere). The game does not use it.</li>
<li>A pasted lamp loads in the game: it takes the copied lamp's load settings (inteng's paste was in the editor only).</li>
<li>The spin is not saved into the level (inteng saved the turned marker).</li></ul>

#### Lighting the doors

<p>For: doors lit right when shut: the level is lit with the doors in the state you choose.</p>
<ol><li><b>Light Sourcing</b>, <b>Doors, Close</b>: every door drawn shut.</li></ol>
<div>

<img src="images/ldopen.png" alt="Light Sourcing: a door open" width="1008">

Open.

<img src="images/ldshut.png" alt="Doors, Close" width="1008">

Doors, Close.
<ol><li value="1">Drawn shut: Save Intensities lights them so.</li></ol>

</div>
<ol start="2"><li><b>Mode, Save Intensities for Game</b>: lit with the doors shut, as inteng did. <b>Doors, Open</b> draws them open again.</li>
<li>Smooth shading on a rounded object: <b>Select, Object</b>, click it, <b>Edge, Soft</b>, type the largest angle to smooth across,
<kbd>Return</kbd>.</li></ol>

<img src="images/lsoft.png" alt="Edge, Soft" width="1008">

Edge, Soft.
<ol><li value="1">How many points got a new normal; the view is lit again.</li></ol>

<details><summary><span>Every menu item and its state</span> <span><b>26</b> work · <b>2</b> not built yet · of 28</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Exit</td><td><span>Not built yet</span></td></tr><tr><td>Mode</td><td>Save Intensities for Game</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Save Intensities for Tools</td><td><span>Works</span></td></tr><tr><td>Doors</td><td>Close</td><td><span>Works</span></td></tr><tr><td>Doors</td><td>Open</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Hide All</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Unhide All</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Toggle on/off</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Switch all on</td><td><span>Works</span></td></tr><tr><td>Select</td><td>Object</td><td><span>Works</span></td></tr><tr><td>Select</td><td>Light</td><td><span>Works</span></td></tr><tr><td>Edge</td><td>Soft</td><td><span>Works</span></td></tr><tr><td>Help</td><td>General</td><td><span>Works</span></td></tr><tr><td>Help</td><td>Screenshot</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit</td><td><span>Not built yet</span></td></tr><tr><td>Mode</td><td>Save Intensities for Game</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Save Intensities for Tools</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Hierarchy</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Sequence</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Hide All</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Unhide All</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Toggle on/off</td><td><span>Works</span></td></tr><tr><td>Lights</td><td>Switch all on</td><td><span>Works</span></td></tr><tr><td>Select</td><td>Object</td><td><span>Works</span></td></tr><tr><td>Select</td><td>Light</td><td><span>Works</span></td></tr><tr><td>Edge</td><td>Soft</td><td><span>Works</span></td></tr><tr><td>Help</td><td>General</td><td><span>Works</span></td></tr><tr><td>Help</td><td>Screenshot</td><td><span>Works</span></td></tr></tbody></table></div></details>

[Back to the contents](#contents)

---

#### A level that holds hierarchies

<p>For: a level file that holds model objects with hierarchies (the weapons of a HUD file, <code>MelPyth_MarHUD.RIF</code> here). <b>Mode, Light Sourcing</b> shows the screen with a <b>Hierarchy</b> menu in place of the Doors menu: the editor picks it by what the level holds, as the old editor does, so you do not choose it. Everything else on the screen works as on the pages above (the Lights, Select, Edge and Help menus, the keys, saving the intensities); only <b>Doors, Close</b> and <b>Open</b> are not there.</p>
<p>This part was written from a test run of this build on the HUD file, on its light <code>light_1</code>. Each menu row is shown lit in its menu, then what it does. The file has eight weapons laid out in a row, two hands and their shells, and one room with no walls: nothing here is a level to play.</p>

<ol><li>On the first screen, <b>Mode, Light Sourcing</b>.</li></ol>

<img src="images/lsh-mode-menu.png" alt="The Mode menu on the first screen with Light Sourcing lit; the HUD file's weapons are drawn as lines" width="1008">

<img src="images/lsh-entered.png" alt="The Light Sourcing screen: the view is black but for the two lights' markers" width="1008">

The Light Sourcing screen for this file. The status line says <b>Light Sourcing (with Hierarchy)</b>.
<ol><li value="1">The markers of the file's two lights.</li><li value="2">Top left: the view distance and the ambience.</li></ol>

<p>The view is lit by the file's own lights, and only what a light reaches shows. These two lights reach little, so the weapons are black: the short row of dots near the top marker is the end of the row of weapons, seen edge on. The camera here is 4200 mm from the first light, 45 degrees up.</p>

<ol start="2"><li>Press <kbd>B</kbd>: the headlight lights what the camera looks at.</li></ol>

<img src="images/lsh-headlight.png" alt="The headlight on: the eight weapons in a row, a sniper rifle below them, two hands and shells, with the two light markers" width="1008">

The headlight on. The status line says <b>Headlight: on</b>.
<ol><li value="1">The weapons, in a row.</li><li value="2">The sniper rifle, with one light's marker at its rear; the other light's marker is at the top of the row.</li><li value="3">The two hands, and the shells beside them.</li></ol>

#### Choosing a model and a sequence

<p>For: telling the editor which hierarchy and which sequence of it the work is for.</p>
<ol><li><b>Hierarchy, Hierarchy</b>.</li></ol>

<img src="images/lsh-hierarchy-menu.png" alt="The Hierarchy menu with Hierarchy lit" width="1008">

<img src="images/lsh-hierarchy-list.png" alt="The Select Hierarchy window listing the file's eight weapons" width="1008">

<b>Select Hierarchy</b> lists the hierarchies the file holds: AutoShotgun, GSS50, M79, RailGun, ScopeRifle, Shotgun, Sniper and Taurus. The status line says that the vertex normals were made again from the polygons: the old editor does this after every Hierarchy and Sequence choice.

<ol start="2"><li>Press <kbd>Enter</kbd> to take the first one. A second window, <b>Select Sequence</b>, opens by itself.</li></ol>

<img src="images/lsh-sequence-list.png" alt="The Select Sequence window listing the first model's two sequences" width="1008">

The sequences of the first model: MarineHUD_Standard_Fire and MarineHUD_secondary_fire.

<ol start="3"><li>Press <kbd>Enter</kbd> again to take the first sequence.</li></ol>

<img src="images/lsh-chosen.png" alt="Back on the view; the status line says Sequence 1 is selected" width="1008">

The status line says <b>Sequence 1 selected</b>. The view does not change: the choice is what the following work is for, not a picture.

#### Choosing another sequence

<p>For: changing the sequence without changing the model.</p>
<ol><li><b>Hierarchy, Sequence</b>.</li></ol>

<img src="images/lsh-sequence-menu.png" alt="The Hierarchy menu with Sequence lit" width="1008">

<img src="images/lsh-sequence-again.png" alt="The Select Sequence window again, over the same view" width="1008">

<b>Select Sequence</b> opens at once, for the model chosen before; <kbd>Enter</kbd> takes the first row.

## Hierarchy (animation)

> Written from a test run of this build (Windows, hidden, on the HUD weapons file `MelPyth_MarHUD.RIF`). The view on this screen is the model's own camera, not one placed 45 degrees up and 135 round: for a HUD weapon it is the weapon as the player holds it (**C** switches that camera off and on). Every row is shown lit, then what it does. Everything here is what the editor shows; none of it was played in the game.

<p>Hierarchy: watching a model's animations and editing how they are marked. HUD weapons, aliens, marines, predators.</p>

#### Playing a model's animation

<p>For: watching a weapon, alien or marine move, before changing it.</p>
<ol><li>Open the model's own file (here the HUD weapons file). <b>Mode &gt; Hierarchy</b>.</li>
<li>Right-click: <b>Select Hierarchy</b> (<kbd>H</kbd>): the models inside the file. Pick one; the <b>Select Sequence</b> window opens by itself (<kbd>S</kbd> brings it back). Pick a sequence: the model stands at the start of it.</li>
<li><kbd>P</kbd> plays it, <kbd>O</kbd> stops it; <kbd>N</kbd> and <kbd>M</kbd> go to the previous and next key frame; <kbd>R</kbd> puts every sequence back to its start.</li></ol>

<img src="images/hh-popup.png" alt="The right-click pop-up with Select Hierarchy lit" width="800">

The pop-up: <b>Select Hierarchy</b>, <b>Select Sequence</b>, <b>Add delta</b>, <b>Remove delta</b>, <b>Flag delta</b>, <b>Add keyframe flag</b> and <b>Remove keyframe flag</b> (the last three open a list of rows).

<img src="images/hh-hier-list.png" alt="The Select Hierarchy list over the file's models: AutoShotgun, GSS50, M79, RailGun, ScopeRifle, Shotgun, Sniper, Taurus" width="1008">

<b>Select Hierarchy</b>: a file of HUD weapons holds eight models. Until one is picked, they all stand piled at the model's origin, which from this camera is the lower left corner of the view.

<img src="images/hh-seq-list.png" alt="The Select Sequence list with two sequences and the first model standing in the view" width="1008">

<b>Select Sequence</b>: the first model's two sequences, <b>MarineHUD_Standard_Fire</b> and <b>MarineHUD_secondary_fire</b>. Only the chosen model is drawn: the level's other objects are hidden while you are here.

<img src="images/hh-pile.png" alt="Almost the whole view black; a piece of hand and weapon at the very lower left corner" width="1008">

If you give up the sequence window with <kbd>Esc</kbd>, the parts stand piled at the model's origin, unturned: here only a corner of the pile is in the view, at its lower left.

<ol start="4"><li><kbd>P</kbd> plays the sequence: the status words stay (<b>Sequence 1 selected (no platform speed in it yet)</b>); the text lines at the top left show the key frame and the timer moving.</li></ol>

<img src="images/hh-playing.png" alt="The weapon in the middle of its sequence; the text lines show key frame 4 and the timer" width="1008">

The weapon while the sequence plays (key frame 4 in the text lines).

<ol start="5"><li><kbd>D</kbd> and <kbd>F</kbd> go to the previous and next sequence. Every sequence starts from the same pose, so the picture hardly changes; the sequence's name in the text lines at the top left is what changes.</li></ol>

<img src="images/hh-next-seq.png" alt="The same weapon pose; the text lines name MarineHUD_secondary_fire" width="1008">

After <kbd>F</kbd>: <b>MarineHUD_secondary_fire</b>.

<ol start="6"><li>A left click on a part of the model selects that section: <b>Hierarchy: section SPASHandle selected</b>. A click on nothing says <b>Hierarchy: no section under the click</b>.</li></ol>

#### The words

<div><table><thead><tr><th>Word</th><th>What it is</th></tr></thead><tbody>
<tr><td>Hierarchy</td><td>One animated model inside a file: a tree of sections (barrel, hand, magazine). A HUD file holds several: this one has eight weapons.</td></tr>
<tr><td>Section</td><td>One part of the model, with its own shape and its place in the tree. Click one to select it.</td></tr>
<tr><td>Sequence</td><td>One animation of the model (MarineHUD_Standard_Fire), with key frames and a length in seconds.</td></tr>
<tr><td>Key frame</td><td>One pose of a sequence; the sequence moves from one to the next.</td></tr>
<tr><td>Delta</td><td>A sequence played on top of another one, as a change from a reference frame (the first, the middle or the current one): recoil on top of standing still.</td></tr>
<tr><td>Key frame flag</td><td>A mark 0 to 9 on a key frame that the game's code reads when the animation reaches it: a footstep, a hit that lands, a blocked blow. Each flag has a name, which the status line says when you set it (0 Blocking, 1 Cause Damage, 2 Can Be Blocked, 3 Invincible, 4 Left Step, 5 Right Step, 6 Hit Floor Thud, 7 Hit Floor Sound, 8 Metal Chink, 9 Jump Now).</td></tr>
<tr><td>Frame sound</td><td>A sound played when a sequence reaches a key frame.</td></tr>
<tr><td>Shape set, collection</td><td>Alternate shapes for some sections (another helmet), and a named group of such sets. A file that has none (this HUD file) does nothing on these rows.</td></tr>
</tbody></table></div>

<ol><li><b>Help</b> (the bar) shows the keys of this screen on a black page; a click closes it.</li></ol>

<img src="images/hh-help.png" alt="The keys page: H, S, P, O, N, M, 0-9, Q, C, D, F, U and I, Shift+D, Return, T, W" width="1008">

The keys page, among them <kbd>C</kbd> (use of the camera root, for HUD weapons), <kbd>D</kbd> / <kbd>F</kbd> (previous and next sequence), <kbd>Return</kbd> (save changes) and <kbd>T</kbd> and <kbd>W</kbd> (text and wireframe).

#### Deltas

<p>For: a move played on top of another. The delta rows were tried on this file, which has no sequence marked as a delta.</p>
<ol><li>Right-click, <b>Flag delta</b>: <b>Not a delta sequence</b>, <b>Deltas relative to first frame</b>, <b>Deltas relative to middle frame</b>, <b>Deltas relative to current frame</b>. Each says what it set, with the number of sections (45 here): for example <b>Deltas relative to first frame (45 sections)</b>.</li>
<li><b>Add delta</b> on this file says why it cannot: <b>None of the sequences have been flagged as delta sequences</b>.</li></ol>

<img src="images/hh-delta-none.png" alt="A message: None of the sequences have been flagged as delta sequences, with Ok" width="1008">

<b>Add delta</b> before any sequence is flagged.

<ol start="3"><li><b>Remove delta</b>: <b>Remove delta: the deltas playing over the main sequence are taken away</b>.</li></ol>

#### Key frame flags

<ol><li>Right-click, <b>Add keyframe flag</b> and a number 0 to 9 (or the key itself, <kbd>0</kbd> to <kbd>9</kbd>) puts the flag on the key frame shown: <b>Add keyframe flag 6 Hit Floor Thud (frame 1)</b>. The text lines at the top left then carry a line naming it.</li></ol>

<img src="images/hh-flag.png" alt="The text lines at the top left with a line: Flag 0 'Blocking' at 0" width="1008">

Flag 0 on key frame 0: the line <b>Flag 0 'Blocking' at 0</b> appears in the text lines.

<ol start="2"><li><b>Remove keyframe flag</b> and a number takes it off: <b>Remove keyframe flag 6 Hit Floor Thud (frame 1)</b>.</li></ol>

#### Looking at a model: the View mode menu

<ol><li><b>View mode &gt; Dummy Objects</b>: <b>Dummy Objects: on (a cube of 400 mm and three axes are shown at the model's place)</b>. The model is drawn with its boxes and axes.</li></ol>

<img src="images/hh-dummy.png" alt="The weapon with white cubes and coloured axes drawn at its sections" width="1008">

Dummy objects on.

<ol start="2"><li><b>View mode &gt; Alien</b>: <b>Alien: the view's projection scale is 160 (the alien's wider view)</b>; <b>Marine</b> says <b>Marine: the view's projection scale is 320 (the marine's view)</b>. The alien view is the smaller picture.</li></ol>

<img src="images/hh-alien.png" alt="The same model drawn smaller" width="1008">

The alien's view.

<ol start="3"><li><b>Adaptive Degradation</b>: <b>Adaptive Degradation: on (the view picks the model's detail level by the distance of the camera)</b>. <b>Hierarchy &gt; Calculate Bounding Box</b>: <b>Calculated bounding box (2 sequences; x -481 to 835, y -38 to 1189, z -825 to 2162)</b>. <b>Save changes to sequence times</b>: <b>Save changes to sequence times: on</b>; the text lines then say <b>(Saving Seq. Times)</b>.</li></ol>

#### Windows the other rows open

<ol><li><b>Hierarchy &gt; Copy Hierarchy</b> asks for the new model's name.</li></ol>

<img src="images/hh-copy-window.png" alt="A window: Type name of new hierarchy, with a text box, Ok and Cancel" width="1008">

<b>Copy Hierarchy</b>.

<ol start="2"><li><b>Hierarchy &gt; Change object for section</b> and <b>Attach shape to bones</b> say <b>Please select an object first</b> when nothing is picked.</li><li><b>Sound &gt; New sound</b> asks for a sound number; <b>Clear frame sound</b> says <b>Frame sound cleared (frame 1)</b>.</li></ol>

<img src="images/hh-sound-window.png" alt="A window: Select sound index, with 13 typed in, Ok and Cancel" width="1008">

<b>New sound</b>.

<ol start="4"><li><b>Shape Sets &gt; Select Single Set</b> works when the file has alternate shape sets and does nothing, and says nothing, on this file, which has none. <b>Set Properties</b> then says <b>Please select a single shape set</b>; the collection rows say <b>Please select a shape set collection first</b> or <b>You must select a shape collection first</b>.</li></ol>

<img src="images/hh-single-set.png" alt="A message: Please select a single shape set, over the white floor strip" width="1008">

<b>Set Properties</b> with no set selected. (The white strip is the platform floor, left on from the step before.)

#### Platform

<ol><li><b>Platform &gt; Toggle on/off</b> draws a white floor strip, 2 m wide and 20 m long, at height 0, as inteng does when it finds no <code>Platform.rim</code> file: <b>Platform: on</b>. The strip is a plain white shape; a textured, scrolling floor is not built yet.</li><li><b>Platform &gt; Set speed</b> asks for the speed in mm/s.</li></ol>

<img src="images/hh-platform.png" alt="A white floor strip crossing the view from top left to the lower right; a platform speed in m/s at the top" width="1008">

The platform floor.

<img src="images/hh-platform-speed.png" alt="A window: Platform speed in mm/s, with 3000 typed in" width="1008">

<b>Set speed</b>.

#### Saving

<ol><li><kbd>Return</kbd> saves a changed model. <b>Mode &gt; Exit</b> saves it without asking and goes back to the first screen: <b>Camera position saved</b>. In the test run this page was made from, a changed model's line reads <b>Saved a copy: MelPyth_MarHUD-edited.rif; Camera position saved</b>, because a hidden test run writes a copy in its own folder and never the file it opened; the editor you run writes over the file you opened and keeps the one before as <code>.bak</code> (see Start here, Saving).</li></ol>

<img src="images/hh-exit.png" alt="The first screen: the level's lines, the four text lines at the top left" width="1008">

After <b>Mode &gt; Exit</b>.

#### Not tried in this run

<p>The list of the models' Select Hierarchy (a click on a row; the run took the first row with <kbd>Return</kbd>); the delta play keys (<kbd>Shift+P</kbd>, <kbd>Shift+O</kbd> and the others) and <b>Add delta</b> on a file that has a delta sequence; the keys <kbd>0</kbd> to <kbd>9</kbd> on a key frame (the pop-up rows were tried); <kbd>Ctrl+R</kbd> and <kbd>Ctrl+F</kbd>; what Copy Hierarchy, Change object for section, Attach shape to bones and the Sound and Shape Sets rows do to a model (the run shows the window each opens, or the words it says when nothing is picked); and that a flag edited before Exit is in the saved copy.</p>

<details><summary><span>Every menu item and its state</span> <span><b>58</b> work · of 58</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Exit</td><td><span>Works</span></td></tr><tr><td>View mode</td><td>Adaptive Degradation</td><td><span>Works</span></td></tr><tr><td>View mode</td><td>Dummy Objects</td><td><span>Works</span></td></tr><tr><td>View mode</td><td>Dummy Object Size</td><td><span>Works</span></td></tr><tr><td>View mode</td><td>Marine</td><td><span>Works</span></td></tr><tr><td>View mode</td><td>Alien</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Calculate Bounding Box</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Save changes to sequence times</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Copy Hierarchy</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Change object for section</td><td><span>Works</span></td></tr><tr><td>Hierarchy</td><td>Attach shape to bones</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>New sound</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Edit sound</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Delete sound</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Apply frame sound</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Clear frame sound</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Copy between hierarchies</td><td><span>Works</span></td></tr><tr><td>Platform</td><td>Toggle on/off</td><td><span>Works</span></td></tr><tr><td>Platform</td><td>Set speed</td><td><span>Works</span></td></tr><tr><td>Platform</td><td>Set angle</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Select Single Set</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Set Properties</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Select Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Collection Voice Index</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Create Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Delete Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Add to Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Remove from Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Rename Collection</td><td><span>Works</span></td></tr><tr><td>Shape Sets</td><td>Help</td><td><span>Works</span></td></tr><tr><td></td><td>Select Hierarchy</td><td><span>Works</span></td></tr><tr><td></td><td>Select Sequence</td><td><span>Works</span></td></tr><tr><td></td><td>Add delta</td><td><span>Works</span></td></tr><tr><td></td><td>Remove delta</td><td><span>Works</span></td></tr><tr><td>Flag delta</td><td>Not a delta sequence</td><td><span>Works</span></td></tr><tr><td>Flag delta</td><td>Deltas relative to first frame</td><td><span>Works</span></td></tr><tr><td>Flag delta</td><td>Deltas relative to middle frame</td><td><span>Works</span></td></tr><tr><td>Flag delta</td><td>Deltas relative to current frame</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>0</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>1</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>2</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>3</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>4</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>5</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>6</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>7</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>8</td><td><span>Works</span></td></tr><tr><td>Add keyframe flag</td><td>9</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>0</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>1</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>2</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>3</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>4</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>5</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>6</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>7</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>8</td><td><span>Works</span></td></tr><tr><td>Remove keyframe flag</td><td>9</td><td><span>Works</span></td></tr></tbody></table></div></details>

[Back to the contents](#contents)

---

## Texture Map

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe). Behaviour is traced from inteng's own code.

<p>Putting pictures on polygons. Each visit starts selecting <b>by polygon</b>, and <b>Exit</b> lets the selection go, as inteng.</p>

> Written from test runs of this build (Linux, OpenGL) on Invasion. The first parts are one short run on a floor polygon in plain view, so each change shows on the polygon. The table at the end is from a run that covers every other row of the screen. Each menu row is shown lit in its menu, then what it does. Everything here is what the editor shows; none of it was played in the game.

<p>Texture Map: which picture is on each polygon of a level, and how it sits there. Pick polygons, put a picture on them, move and turn the picture on the polygon, and bring in pictures of your own.</p>

#### Picking a polygon

<p>For: any change to a polygon's texture starts with picking it. Stand where the polygon is in plain view, about 2 m away: here the camera is in a corridor, looking down at its floor.</p>
<ol><li>Texture Map shows the level as the game draws it. The bar across the top has <b>Mode</b>, <b>Options</b>, <b>Misc</b>, <b>Anim</b>, <b>Copy Texturing</b>, <b>Selection</b>, <b>Import</b> and <b>AvPx Sky Map</b>.</li></ol>

<img src="images/tm-scene.png" alt="Texture Map: a corridor seen from its start, looking down at the floor" width="1008">

The floor, before a pick.

<ol start="2"><li>Click the floor. The polygon turns yellow and the status line names it.</li></ol>

<img src="images/tm-picked.png" alt="After the click: the floor polygon is yellow and the status line says polygon 692 selected" width="1008">

The polygon, picked.
<ol><li value="1">Yellow is what is selected.</li><li value="2">The status line: <b>Texture Map: polygon 692 selected (picture number 13, 4 corners); 1 selected</b>.</li></ol>
<p>Texture Map picks the polygon nearest along the line of your click, <b>including a face seen from behind</b>. From above, a click on a room's floor can meet the room's ceiling first: it is picked, but it is not drawn from that side, so nothing turns yellow. Stand inside the room, or where the polygon you want is the nearest thing under the pointer.</p>

#### Putting a picture on the polygon

<p>For: the picked polygon gets a texture of the level.</p>
<ol><li>Right-click: <b>Select Texture</b>.</li></ol>

<img src="images/tm-selecttexture-menu.png" alt="The right-click pop-up with Select Texture lit" width="1008">

<ol start="2"><li>The texture chooser opens: every picture the level can use. The wheel or the bar on the right scrolls; <kbd>Esc</kbd> keeps what is there.</li></ol>

<img src="images/tm-chooser.png" alt="The texture chooser: a grid of pictures with their names, 1259 pictures" width="1008">

The chooser.
<ol><li value="1">Each picture with its name.</li><li value="2">The foot: <b>A left click picks the picture; the wheel or the bar on the right scrolls; Esc keeps it as it is. 1259 pictures</b>.</li></ol>

<ol start="3"><li>A left click on a picture puts it on the polygon (here <code>palmtree.RIM</code>).</li></ol>

<img src="images/tm-palm.png" alt="The floor polygon, still yellow, with a faint pattern of leaf shadows in it" width="1008">

The polygon with its new picture.
<ol><li value="1">The polygon is still yellow because it is selected; the new picture shows only faintly through the yellow (the shadows of leaves), and the texture window below shows it whole.</li><li value="2">The status line: <b>Texture Map: picture graphics/Custom/palmtree/palmtree.RIM put on 1 polygon</b>.</li></ol>

<ol start="4"><li><kbd>Tab</kbd> opens the texture window for the picked polygon: the bar becomes <b>Mode</b>, <b>Texture</b>, <b>Help</b>, the polygon's corners are listed top left, and its picture is shown at the bottom right. <kbd>Tab</kbd> again leaves it.</li></ol>

<img src="images/tm-window.png" alt="The texture window: the corners listed top left, a thumbnail bottom right" width="1008">

The texture window.

<ol start="5"><li>In the texture window, right-click: <b>Next Texture</b> and <b>Prev Texture</b> put the next picture of the level's list, or the one before, on the polygon.</li></ol>

<img src="images/tm-next-menu.png" alt="The texture window's pop-up with Next Texture lit" width="1008">

<img src="images/tm-next.png" alt="After Next Texture: the floor polygon shows the Triggered Plot picture in bright green, the same picture large at the bottom right" width="1008">

After <b>Next Texture</b>.
<ol><li value="1">The floor polygon takes the new picture; the picture is shown large at the bottom right.</li><li value="2">The status line: <b>Texture Map: picture graphics/FMVs/triggered_plot.RIM put on 1 polygon</b>.</li></ol>

<img src="images/tm-prev.png" alt="After Prev Texture: the palm tree again, large at the bottom right" width="1008">

<b>Prev Texture</b> goes back: <b>Texture Map: picture graphics/Custom/palmtree/palmtree.RIM put on 1 polygon</b>.

#### Importing a picture of your own

<p>For: a PNG or BMP of your own as a texture. <b>Import, Import texture...</b> makes a new picture for the open level, saved under <code>graphics\Custom</code>, and offers it in Texture Map at once. <kbd>Tab</kbd> back to the level first.</p>
<ol><li><b>Import, Import texture...</b></li></ol>

<img src="images/tm-import-menu.png" alt="The Import menu with Import texture lit; Rename texture and Replace texture below it" width="1008">

<ol start="2"><li>The editor's own file picker opens. Choose the picture, or type its name or its path (here <code>wall.png</code>, in the folder the editor runs in).</li>
<li>A form asks for the texture's name and size.</li></ol>

<img src="images/tm-import-form.png" alt="Import texture: Name wall, 128 x 128 ticked, Fit ticked, Crop, Stretch and Fit's bars see-through" width="1008">

The form.
<ol><li value="1">The words: <b>A texture for the open level, made from wall.png and saved under graphics\Custom: it is offered in Texture Map at once</b>.</li><li value="2">Name, then the size: <b>128 x 128</b> (ticked), <b>256 x 256</b> or <b>512 x 512</b>.</li><li value="3">How the picture fits its square: <b>Fit</b> (all of it, bars round it), <b>Crop</b> (the middle that fills it), <b>Stretch</b> (all of it, out of shape), and <b>Fit's bars see-through</b>.</li></ol>

<ol start="4"><li>Click <b>Ok</b>. The texture is made.</li></ol>

<img src="images/tm-import-done.png" alt="After Ok: the status line says the picture was imported as texture 37; the polygon is as before" width="1008">

After <b>Ok</b>. The status line: <b>Imported Custom\Invasion\wall01.RIM as texture 37: 64 x 64 made 128 x 128, 14880 colours made 256. Save the level to keep it; in Texture Map now (Next / Prev Texture, or the chooser)</b>. The polygon still has its old picture.

<ol start="5"><li>The new picture is in the chooser: right-click, <b>Select Texture</b>, and look for <code>wall01.RIM</code>.</li></ol>

<img src="images/tm-chooser2.png" alt="The chooser with wall01.RIM among the pictures, next to the palm tree, whose frame is yellow" width="1008">

The chooser, with <code>wall01.RIM</code> in it.

<ol start="6"><li>Click it: it goes on the polygon.</li></ol>

<img src="images/tm-import-put.png" alt="The floor polygon now shows the imported picture, a colour gradient with a yellow diagonal line" width="1008">

The imported picture, on the polygon.
<ol><li value="1">The polygon shows the picture you imported.</li><li value="2">The status line: <b>Texture Map: picture graphics/Custom/Invasion/wall01.RIM put on 1 polygon</b>.</li></ol>
<p><b>Mode, Save</b> keeps the level and the new picture.</p>

<ol start="7"><li><b>Import, Rename texture...</b> names the picked texture again: a new file is made and the old one is left. <b>Replace texture...</b> asks you to drop a new picture for it. <kbd>Esc</kbd> gives either up (<b>Rename texture: nothing renamed</b>). One of Rebellion's own pictures keeps its name: the status line says so and points at Replace texture.</li></ol>

<img src="images/tm-rename-menu.png" alt="The Import menu with Rename texture lit" width="1008">

<img src="images/tm-rename-window.png" alt="Rename texture Custom Invasion wall01.RIM: a new file is made, the old one is left; the name wall01 to edit, Ok and Cancel" width="1008">

The window.


#### Picking more polygons

<p>For: giving a picture to a whole wall, floor or object. <b>Selection</b> chooses how a click or a drag picks. These pictures are taken from inside the corridor, so the yellow is seen on the faces that are drawn.</p>
<ol><li><b>Selection, by Object</b>: a click takes the whole object the polygon belongs to.</li></ol>

<img src="images/tm-more-menu.png" alt="The Selection menu with by Object lit: by Polygon, by Object, by Element, Rect (In or On), Rect (In), Vertex, Invert, Angle, Set 'Arrow' Repeat Count" width="1008">

<img src="images/tm-more-object.png" alt="After a click on the floor: the whole corridor, floor, walls and ceiling, is yellow" width="1008">

The object, selected.
<ol><li value="1">Yellow is what is selected: the floor and the walls of the corridor.</li><li value="2">The status line: <b>Texture Map: the object selected: 881 polygons, 881 selected</b>.</li></ol>

<ol start="2"><li>Right-click: <b>Clear Selection</b> lets everything go (<b>Texture Map: all polygons deselected</b>).</li></ol>

<img src="images/tm-more-clear-menu.png" alt="The right-click pop-up with Clear Selection lit" width="1008">

<ol start="3"><li><b>Selection, Rect (In or On)</b>, then drag a rectangle with the left button: it takes every polygon it touches. <b>Rect (In)</b> takes only those wholly inside it. <kbd>Shift</kbd> with a drag or a click takes polygons out again.</li></ol>

<img src="images/tm-more-rect-menu.png" alt="The Selection menu with Rect (In or On) lit" width="1008">

<img src="images/tm-more-rect.png" alt="After a drag: the left wall and the near floor are yellow, the far floor and the right wall are not" width="1008">

After a drag.
<ol><li value="1">The left wall and the floor under the rectangle are yellow; the rest is not.</li><li value="2">The status line: <b>Texture Map: the rectangle selected 72 polygons (Rect (In or On)), 72 selected</b>.</li></ol>

<ol start="4"><li>Clear the selection again. <b>Selection, Angle</b> asks for an angle from the vertical (here <code>30</code>, then <b>Ok</b>): it takes every polygon of the level within that angle, which is the floors and the ceilings.</li></ol>

<img src="images/tm-more-angle-menu.png" alt="The Selection menu with Angle lit" width="1008">

<img src="images/tm-more-angle.png" alt="After Angle: the floor is yellow, the walls are not" width="1008">

After <b>Angle</b>.
<ol><li value="1">The floor is yellow, the walls are not. The ceiling is out of this view.</li><li value="2">The status line: <b>Texture Map: selected the polygons within 30 degrees of vertical: 3316 polygons, 2980 selected</b>. (The count is the whole level's; the picture shows the part in view.)</li></ol>

<ol start="5"><li><b>Selection, Invert</b> asks you to click an object, then turns that object's selection over: what was selected is not, and what was not is.</li></ol>

<img src="images/tm-more-invert-menu.png" alt="The Selection menu with Invert lit" width="1008">

<img src="images/tm-more-invert.png" alt="After Invert: the floor is no longer yellow, the walls are" width="1008">

After <b>Invert</b>.
<ol><li value="1">The floor, selected a moment ago, is not; the walls of the same object are.</li><li value="2">The status line: <b>Texture Map: selection inverted over the object: 881 polygons toggled, 3637 selected</b>.</li></ol>

<p>Also in the bar: <b>by Element</b>, <b>Vertex</b> (a click takes the corner nearest it) and <b>Set 'Arrow' Repeat Count</b>. A pop-up of the right button has <b>Clear Selection</b>, <b>Hide Selection</b>, <b>Hide Unselected</b> and <b>Show All</b>; their status lines are in the table.</p>

#### The rest of the bar, by its status words

<p>The run covered every other row of the bar and the pop-ups. Their pictures show little (a flag or a hidden polygon is a small part of the view, and the polygon the run works on is out of sight), so for these the editor's own words are given: the status line each row leaves.</p>

<details><summary><span>Every other row and what it said (130)</span></summary><div><table><thead><tr><th>Row</th><th>The status line after it</th></tr></thead><tbody>
<tr><td>Select As: Triangle</td><td>Texture Map: selecting as triangles (one polygon of the file at a time)</td></tr>
<tr><td>Select As: Quad</td><td>Texture Map: selecting as quads (a polygon is selected with the one it was merged with)</td></tr>
<tr><td>Select on GotoPoly</td><td>Texture Map: Select on GotoPoly on</td></tr>
<tr><td>Select on GotoPoly, off again</td><td>Texture Map: Select on GotoPoly off</td></tr>
<tr><td>Selection: by Polygon</td><td>Texture Map: selecting by Polygon (a left click selects, Shift deselects; Ctrl takes the whole object)</td></tr>
<tr><td>Selection: by Element</td><td>Texture Map: selecting by Element (a left click selects, Shift deselects; Ctrl takes the whole object)</td></tr>
<tr><td>Selection: Rect</td><td>Texture Map: selecting Rect (In) (drag a rectangle with the left button; Shift deselects)</td></tr>
<tr><td>Selection: Vertex</td><td>Texture Map: selecting Vertex (a left click takes the corner nearest the click of the polygon under it, up to 4 of one shape; Shift takes one out; then Misc &gt; Poly edit: Create poly)</td></tr>
<tr><td>Selection: by Polygon again</td><td>Texture Map: selecting by Polygon (a left click selects, Shift deselects; Ctrl takes the whole object)</td></tr>
<tr><td>Selection: Set 'Arrow' Repeat Count</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Clear Selection</td><td>Texture Map: all polygons deselected</td></tr>
<tr><td>Hide Selection</td><td>Texture Map: 1 polygon hidden (Show All brings them back)</td></tr>
<tr><td>Show All: Don't select</td><td>Texture Map: 1 polygon shown again</td></tr>
<tr><td>Hide Unselected</td><td>Texture Map: 22651 polygons hidden (Show All brings them back)</td></tr>
<tr><td>Show All: Select</td><td>Texture Map: 19884 polygons shown again and selected</td></tr>
<tr><td>Clear Selection, to leave it clear</td><td>Texture Map: all polygons deselected</td></tr>
<tr><td>Polys Shown: Untextured</td><td>Texture Map: Polys Shown: Untextured</td></tr>
<tr><td>Polys Shown: Textured</td><td>Texture Map: Polys Shown: Textured</td></tr>
<tr><td>Select Colour</td><td>Not in the editor yet: one of the old editor's items, coming in a later version</td></tr>
<tr><td>Texture: Select</td><td>Texture Map: the texture chooser (a left click picks the texture, the wheel or the bar scrolls, Esc cancels)</td></tr>
<tr><td>Texture: Reset Source Rect</td><td>Texture Map: Reset Source Rect: the texture area is the whole picture, 0,0 to 128,128</td></tr>
<tr><td>Toggle Texture Resize</td><td>Texture Map: Resizing Texture on</td></tr>
<tr><td>Set Default Size: x1/4</td><td>Texture Map: Texture Scale x1/4</td></tr>
<tr><td>Set Default Size: x1/2</td><td>Texture Map: Texture Scale x1/2</td></tr>
<tr><td>Set Default Size: x1</td><td>Texture Map: Texture Scale x1</td></tr>
<tr><td>Set Default Size: x2</td><td>Texture Map: Texture Scale x2</td></tr>
<tr><td>Set Default Size: x3</td><td>Texture Map: Texture Scale x3</td></tr>
<tr><td>Repeating Texture Options: Select Number of Repeats</td><td>Texture Map: Select number of repeats of texture to use (a left click on a cell picks it, Esc cancels)</td></tr>
<tr><td>Repeating Texture Options: Default to 1X1</td><td>Texture Map: Default to 1X1: what the texture area does when the current texture changes</td></tr>
<tr><td>Repeating Texture Options: Maintain Used Area</td><td>Texture Map: Maintain Used Area: what the texture area does when the current texture changes</td></tr>
<tr><td>Repeating Texture Options: Maintain Num Repeats</td><td>Texture Map: Maintain Num Repeats: what the texture area does when the current texture changes</td></tr>
<tr><td>Add 1 to texture area</td><td>Texture Map: Add 1 to texture area on: the texture window is the picture's size plus 1 (the flips, turns, wrap and tile use it)</td></tr>
<tr><td>Texture Across Sel</td><td>Wrap: Choose Polygon for plane</td></tr>
<tr><td>Mode: Polygon</td><td>Texture Map: Mode &gt; Polygon: the polygon screen is the one shown</td></tr>
<tr><td>Mode: Texture</td><td>Texture Map: Mode &gt; Texture: the texture window edits the polygon's nodes (Tab opens it, and Tab again leaves it)</td></tr>
<tr><td>Shift UV Coords</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Scale UV Coords</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Nodes To Corners: Clockwise: Top Left</td><td>Texture Map: the nodes were given to 1 polygon; the nodes are on the corners of the texture area 0,0 to 128,128, clockwise</td></tr>
<tr><td>Nodes To Corners: Clockwise: Top Right</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Nodes To Corners: Clockwise: Bottom Right</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Nodes To Corners: Clockwise: Bottom Left</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Nodes To Corners: Anti-Clockwise: Top Left</td><td>Texture Map: the nodes were given to 1 polygon; the nodes are on the corners of the texture area 0,0 to 128,128, anti-clockwise</td></tr>
<tr><td>Nodes To Corners: Anti-Clockwise: Top Right</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Nodes To Corners: Anti-Clockwise: Bottom Right</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Nodes To Corners: Anti-Clockwise: Bottom Left</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Rotate Nodes: 90 Texture Centre</td><td>Texture Map: Turn A done on 1 polygon</td></tr>
<tr><td>Rotate Nodes: 180 Texture Centre</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Rotate Nodes: 270 Texture Centre</td><td>Texture Map: Turn B done on 1 polygon</td></tr>
<tr><td>Rotate Nodes: 90 Node Centre</td><td>Texture Map: the nodes were given to 1 polygon</td></tr>
<tr><td>Rotate Nodes: 180 Node Centre</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Rotate Nodes: 270 Node Centre</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>X-Flip</td><td>Texture Map: X-Flip done on 1 polygon</td></tr>
<tr><td>Y-Flip</td><td>Texture Map: Y-Flip done on 1 polygon</td></tr>
<tr><td>Copy Texturing: Polygon</td><td>Get UV coords from which polygon: click one (Esc: cancel)</td></tr>
<tr><td>Copy Texturing: Object</td><td>Select object to copy from (a click on one of its polygons; Esc cancels)</td></tr>
<tr><td>Copy Texturing: From Multiple</td><td>You must select at least 2 polygons to copy from</td></tr>
<tr><td>Copy Texturing: To Multiple</td><td>You must select polygons to copy from first</td></tr>
<tr><td>Options: Fake Merge Data</td><td>Texture Map: Fake merge data turned on (the pairing of triangles is a copy that Merge and Unmerge change without writing the file's merge data)</td></tr>
<tr><td>Misc: Merge selected polygons</td><td>Texture Map: Merge selected polygons: 0 pairs made (in the fake merge data only)</td></tr>
<tr><td>Misc: Unmerge selected polygons</td><td>Texture Map: Unmerge selected polygons: 0 pairs parted (in the fake merge data only)</td></tr>
<tr><td>Mode: Merge</td><td>Texture Map: Merge: click a shape, then M views its merged polygons</td></tr>
<tr><td>Mode: Polygon, back to the polygon screen</td><td>Texture Map: the polygons</td></tr>
<tr><td>Flags: Add: No Light</td><td>Texture Map: No Light added to 1 polygon</td></tr>
<tr><td>Flags: Add: Not Visible</td><td>Texture Map: Not Visible added to 1 polygon</td></tr>
<tr><td>Flags: Add: No BFC</td><td>Texture Map: No BFC added to 1 polygon</td></tr>
<tr><td>Flags: Add: Translucency</td><td>Texture Map: Translucency added to 1 polygon</td></tr>
<tr><td>Flags: Remove: No Light</td><td>Texture Map: No Light taken from 1 polygon</td></tr>
<tr><td>Flags: Remove: Not Visible</td><td>Texture Map: Not Visible taken from 1 polygon</td></tr>
<tr><td>Flags: Remove: No BFC</td><td>Texture Map: No BFC taken from 1 polygon</td></tr>
<tr><td>Flags: Remove: Translucency</td><td>Texture Map: Translucency taken from 1 polygon</td></tr>
<tr><td>Flags: View: None</td><td>Texture Map: no flag is viewed</td></tr>
<tr><td>Flags: View: Animation</td><td>Texture Map: the polygons with the flag Animation are shown: 0 found (None puts it back)</td></tr>
<tr><td>Flags: View: No Light</td><td>Texture Map: the polygons with the flag No Light are shown: 6 found (None puts it back)</td></tr>
<tr><td>Flags: View: Not Visible</td><td>Texture Map: the polygons with the flag Not Visible are shown: 414 found (None puts it back)</td></tr>
<tr><td>Flags: View: No BFC</td><td>Texture Map: the polygons with the flag No BFC are shown: 116 found (None puts it back)</td></tr>
<tr><td>Flags: View: Translucency</td><td>Texture Map: the polygons with the flag Translucency are shown: 134 found (None puts it back)</td></tr>
<tr><td>Flags</td><td>Texture Map: Light Corona added to 1 polygon</td></tr>
<tr><td>Flags</td><td>Texture Map: Mirror added to 1 polygon</td></tr>
<tr><td>Flags</td><td>Texture Map: Light Corona taken from 1 polygon</td></tr>
<tr><td>Flags</td><td>Texture Map: Mirror taken from 1 polygon</td></tr>
<tr><td>Flags</td><td>Texture Map: the polygons with the flag Light Corona are shown: 0 found (None puts it back)</td></tr>
<tr><td>Flags</td><td>Texture Map: the polygons with the flag Mirror are shown: 0 found (None puts it back)</td></tr>
<tr><td>Flags</td><td>Texture Map: the polygons with the flag Non-Planar Quads (marked by Split Object) are shown: 0 found (None puts it back)</td></tr>
<tr><td>Misc: Find: Untextured polys</td><td>Texture Map: polygon 257 (1 of 365) - 365 polygons haven't been done; G goes to the next, Shift+G to the previous</td></tr>
<tr><td>Misc: Find: textured poly</td><td>Texture Map: no current texture is chosen yet (Next Texture picks one)</td></tr>
<tr><td>Misc: Find: Invalid PSX UV coords</td><td>Texture Map: polygon 56 (1 of 599) - 599 polygons have invalid PSX UV coordinates (26 brought onto their pictures first); G goes to the next, Shift+G to the previous</td></tr>
<tr><td>Misc: Find and select: Untextured polys</td><td>Texture Map: polygon 257 (1 of 365) - 365 polygons haven't been done, selected; G goes to the next, Shift+G to the previous</td></tr>
<tr><td>Misc: Find and select: textured poly</td><td>Texture Map: no current texture is chosen yet (Next Texture picks one)</td></tr>
<tr><td>Misc: Find and select: Invalid PSX UV coords</td><td>Texture Map: polygon 56 (1 of 599) - 599 polygons have invalid PSX UV coordinates, selected (0 brought onto their pictures first); G goes to the next, Shift+G to the previous</td></tr>
<tr><td>Misc: Fix wrapping textures</td><td>Not in the editor yet: one of the old editor's items, coming in a later version</td></tr>
<tr><td>Misc: Poly edit: Create poly</td><td>Texture Map: Create poly needs Selection &gt; Vertex with 3 or 4 corners held (inteng does nothing otherwise)</td></tr>
<tr><td>Misc: Poly edit: Delete polys</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Misc: Poly edit: Restore polys</td><td>Texture Map: Restore polys: 0 polygons are not flagged for deletion any more</td></tr>
<tr><td>Misc: Poly edit: Delete 0-normal polys</td><td>Texture Map: Delete 0-normal polys: nothing flagged</td></tr>
<tr><td>Misc: Show Removed polys</td><td>Texture Map: Show Removed polys: the 0 flagged polygons are drawn (NAMED: only in the main view)</td></tr>
<tr><td>Misc: Hide Removed polys</td><td>Texture Map: Hide Removed polys: the 0 flagged polygons are not drawn (NAMED: only in the main view)</td></tr>
<tr><td>Misc: Split Object: As Module</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Misc: Split Object: As Placed Obj</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Misc: Recentre Shape</td><td>Recentre object: select a polygon in the object to recentre that object to the centre of the polygon (right button or Esc: cancel)</td></tr>
<tr><td>Select As: Triangle</td><td>Texture Map: selecting as triangles (one polygon of the file at a time)</td></tr>
<tr><td>Anim: Select</td><td>Click on a polygon in animation (Esc cancels)</td></tr>
<tr><td>Anim: Create</td><td>Anim: only triangles of the file can be animated (the game's loader takes no other); nothing was made</td></tr>
<tr><td>Anim: Add Polys</td><td>Anim: no animation is current (Select picks one by a click, Create makes one of the selected polygons)</td></tr>
<tr><td>Anim: Sequence: Next</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Anim: Sequence: Previous</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Anim: Sequence: Add</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Anim: Sequence: Remove</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Anim: Sequence: Copy</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Anim: Sequence: Change Properties</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Anim: Frame: Next</td><td>Anim: no animation is current (Select picks one by a click, Create makes one of the selected polygons)</td></tr>
<tr><td>Anim: Frame: Previous</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Anim: Frame: Add</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Anim: Frame: Remove</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Anim: Set Anim Number</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Anim: Remove Polys</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Anim: Copy</td><td>Get Anim from which polygon (click one in an animation; Esc cancels)</td></tr>
<tr><td>Anim: Play</td><td>Anim: no animation is current (Select picks one by a click, Create makes one of the selected polygons)</td></tr>
<tr><td>Anim: Play All</td><td>Anim: nothing to play</td></tr>
<tr><td>Anim: Destroy</td><td>Anim: no animation is current (Select picks one by a click, Create makes one of the selected polygons)</td></tr>
<tr><td>Options: Show Gouraud</td><td>Texture Map: Show Gouraud toggled</td></tr>
<tr><td>Options: Toggle Flag List</td><td>Texture Map: the flag list is on (the polygon under the pointer is described at the top of the view)</td></tr>
<tr><td>Options: AutoSave</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Options: Show Imported Shapes</td><td>Texture Map: Show Imported Shapes on (they can be selected, but what is done to them is never saved: inteng rebuilds only shapes with no SHPEXTFL)</td></tr>
<tr><td>Misc: Move rel. to poly</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Misc: Help: General</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Misc: Help: Movement</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Mode: Merge, whose bar has its own Help menu</td><td>Texture Map: Merge: click a shape, then M views its merged polygons</td></tr>
<tr><td>Help: General</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Help: Movement</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
<tr><td>Help: Help</td><td>(no new words: it opens a window or a page, or its words are the line before)</td></tr>
</tbody></table></div></details>

#### Mapping a texture onto polygons

<p>For: the right picture on a wall, floor or object, the right way up.</p>
<ol><li><b>Mode, Texture Map</b> on the hub. <b>Left click</b> each polygon: it turns yellow.</li></ol>

<img src="images/tmselect.png" alt="Texture Map on Invasion: four polygons selected" width="1008">

Four polygons selected.
<ol><li value="1">The selected polygons, drawn yellow.</li><li value="2">The polygon picked, its picture and corners, and how many are selected.</li></ol>

<ol start="2"><li><b>Right click, Select Texture</b>: every picture of the level. Left click one: it goes on every selected polygon.</li></ol>
<div>

<img src="images/tmchooser.png" alt="Select Texture: every picture of the level" width="1008">

Select Texture.
<ol><li value="1">Every picture the level has. A left click puts it on the selection; Esc closes without one.</li></ol>

<img src="images/tmpicked.png" alt="The picture on the four polygons" width="1008">

The picture on the four.
<ol><li value="1">The new picture on every selected polygon.</li><li value="2">Its name, and how many polygons took it.</li></ol>

</div>
<ol start="3"><li>Line it up: <kbd>X</kbd> / <kbd>Y</kbd> flip it, <kbd>E</kbd> / <kbd>R</kbd> turn it a quarter. <kbd>T</kbd>, then a click on one polygon:
<b>Wrap</b>, one picture carried across the selection on that polygon's plane. <kbd>Shift</kbd>+<kbd>T</kbd>, then a click: <b>Tile</b>, the picture repeated.</li></ol>
<div>

<img src="images/tmwrap.png" alt="Wrap: the picture carried across the selection" width="1008">

Wrap (T).
<ol><li value="1">One picture carried across all four, on the clicked polygon's plane.</li></ol>

<img src="images/tmtile.png" alt="Tile: the picture repeated" width="1008">

Tile (Shift+T).
<ol><li value="1">The same plane, the picture repeated.</li></ol>

</div>
<ol start="4"><li>By hand: <kbd>Tab</kbd> opens the <b>texture window</b>. <kbd>1</kbd>-<kbd>4</kbd> picks a corner, the arrows move it. <kbd>Tab</kbd> leaves.</li></ol>

<img src="images/tmwindow.png" alt="The texture window (Tab)" width="1008">

The texture window.
<ol><li value="1">The texture window: the polygon's picture, its corners over it.</li><li value="2">The corners' places on the picture.</li><li value="3">The window's keys.</li></ol>

<ol start="5"><li><kbd>Return</kbd> saves the level.</li></ol>
<div><table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody><tr><td><kbd>Left click / Shift+click</kbd></td><td>Select / deselect a polygon</td></tr><tr><td><kbd>L</kbd></td><td>Deselect all</td></tr><tr><td><kbd>Right click</kbd></td><td>The polygon menu: Select Texture, flags, Shift / Scale UV Coords, hide</td></tr><tr><td><kbd>Page Down / Page Up</kbd></td><td>Next / previous picture, without the grid</td></tr><tr><td><kbd>X / Y</kbd></td><td>Flip</td></tr><tr><td><kbd>E / R</kbd></td><td>Turn a quarter, anticlockwise / clockwise</td></tr><tr><td><kbd>T / Shift+T</kbd></td><td>Wrap / Tile, then click the polygon whose plane to use</td></tr><tr><td><kbd>Tab</kbd></td><td>The texture window, and back</td></tr><tr><td><kbd>1-4</kbd></td><td>Choose a corner (texture window)</td></tr><tr><td><kbd>Arrows</kbd></td><td>Move the corner; Shift: 10 at a time; Ctrl: all corners</td></tr><tr><td><kbd>= / -</kbd></td><td>Scale (texture window)</td></tr><tr><td><kbd>&lt; / &gt;</kbd></td><td>Undo / redo</td></tr><tr><td><kbd>Return</kbd></td><td>Save</td></tr><tr><td><kbd>Backspace</kbd></td><td>Undo everything since the last save (asks first)</td></tr></tbody></table></div>

#### Good to know

<ul><li><kbd>Return</kbd> writes the level. <kbd>Backspace</kbd> puts every polygon back as it was at the last <kbd>Return</kbd>.</li>
<li>Leaving with changes not saved asks <i>Would you like to save the changes you have made?</i> <b>No</b> drops them.</li>
<li>Only the level's own pictures are offered. Textures are best made in Blender with BlendRIF.</li></ul>

#### Differences from inteng

<ul><li>The texture window always starts on the first corner (inteng kept the last one, and an arrow could then write past a triangle's corners).</li>
<li>A drag moves only the corners you took (inteng snapped every corner again at any scale but x1).</li></ul>

#### Copying texturing

<p>For: the same picture and mapping on other polygons: a second door of the same shape, a row of panels.</p>
<ol><li>Two objects of the same shape: <b>Copy Texturing, Object</b>. Click the object to copy from, then the one to copy to.</li></ol>

<img src="images/tcopyask.png" alt="Copy Texturing, Object" width="1008">

Copy Texturing, Object.
<ol><li value="1">Select object to copy from: a click on one of its polygons (Esc cancels).</li></ol>

<ol start="2"><li>Some polygons: select the ones to copy from, <b>Copy Texturing, From Multiple</b>. Select the ones to copy to, <b>To Multiple</b>.
<kbd>T</kbd>: copied, matched by how the polygons join.</li></ol>

<img src="images/tcopydone.png" alt="From Multiple, To Multiple, T" width="1008">

Copied.
<ol><li value="1">The texturing of 2 polygons copied, matched by how they join.</li></ol>

<p>No picture of the copied polygons: in the screen tests they are out of view. The status line says what was copied.</p>

#### Animating a texture

<p>For: a screen that flickers, a sign that blinks, a surface that moves.</p>
<ol><li>Select the polygon, <b>Anim, Create</b>: animation 0, one sequence of one frame.</li></ol>

<img src="images/tanim.png" alt="Anim, Create on a selected polygon" width="1008">

Anim, Create.
<ol><li value="1">Animation 0: 1 polygon, sequence 1 of 1, frame 1 of 1, anim number 0.</li></ol>

<ol start="2"><li><b>Anim, Frame, Add</b>: another frame. Give each frame its picture and corners as usual. <b>Anim, Sequence, Add</b>: another sequence.</li>
<li><b>Anim, Set Anim Number</b>: its number. <kbd>Return</kbd> saves.</li></ol>
<ul><li><kbd>1</kbd> / <kbd>2</kbd>: previous / next frame. <kbd>Shift</kbd>+<kbd>1</kbd> / <kbd>2</kbd>: previous / next sequence.</li>
<li><b>Anim, Destroy</b> removes the animation (it asks first).</li></ul>

#### Polygon flags

<p>For: how a polygon behaves in the game, such as lit or not.</p>
<ol><li>Select polygons. Right click, <b>Flags, Add</b>, a flag (here <b>No Light</b>). <b>Flags, Remove</b> takes it off.</li>
<li><b>Flags, View</b>: every polygon with that flag, yellow.</li></ol>

<img src="images/tflagview.png" alt="Flags, View: No Light" width="1008">

Flags, View: No Light.
<ol><li value="1">The polygons with the flag, yellow.</li><li value="2">How many have it.</li></ol>

<ul><li>Right click, <b>Hide Selection</b>: the selected polygons hidden while you work. <b>Show All</b> brings them back.</li></ul>

<img src="images/tflaghide.png" alt="Hide Selection" width="1008">

Hide Selection.
<ol><li value="1">The selected polygon, hidden.</li></ol>

#### Making and splitting polygons

<p>For: filling a gap, or making part of a shape an object of its own (a panel that will move).</p>
<ol><li>A new polygon: <b>Selection, Vertex</b>, click three or four corners, <b>Misc, Poly edit, Create poly</b>: a plain white polygon facing
the camera. Texture it next.</li></ol>

<img src="images/tpoly.png" alt="Misc, Poly edit, Create poly" width="1008">

Create poly.
<ol><li value="1">One polygon made: plain white, facing the camera. Texture it next.</li></ol>

<ol start="2"><li>A new object: select polygons, <b>Misc, Split Object, As Placed Obj</b>, <b>Yes</b>: at the next save they become a placed object
of their own.</li></ol>

<img src="images/tsplit.png" alt="Misc, Split Object, As Placed Obj" width="1008">

Split Object.
<ol><li value="1">The new object's name.</li></ol>

<ul><li>Splits and deleted polygons happen at the save; leaving the mode asks first.</li></ul>
<details><summary><span>Every menu item and its state</span> <span><b>130</b> work · <b>17</b> not built yet · of 147</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Polygon</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Texture</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Merge</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Select As</td><td><span>Not built yet</span></td></tr><tr><td>Options</td><td>Triangle</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Quad</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Polys Shown</td><td><span>Not built yet</span></td></tr><tr><td>Options</td><td>Untextured</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Textured</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Select on GotoPoly</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Repeating Texture Options</td><td><span>Not built yet</span></td></tr><tr><td>Options</td><td>Select Number of Repeats</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Default to 1X1</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Maintain Used Area</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Maintain Num Repeats</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Show Gouraud</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Toggle Flag List</td><td><span>Works</span></td></tr><tr><td>Options</td><td>AutoSave</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Add 1 to texture area</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Fake Merge Data</td><td><span>Works</span></td></tr><tr><td>Options</td><td>Show Imported Shapes</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Help</td><td><span>Not built yet</span></td></tr><tr><td>Misc</td><td>General</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Movement</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Screenshot</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Find</td><td><span>Not built yet</span></td></tr><tr><td>Misc</td><td>Untextured polys</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>textured poly</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Invalid PSX UV coords</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Find and select</td><td><span>Not built yet</span></td></tr><tr><td>Misc</td><td>Untextured polys</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>textured poly</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Invalid PSX UV coords</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Fix wrapping textures (PSX)</td><td><span>Not built yet</span></td></tr><tr><td>Misc</td><td>Merge selected polygons</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Unmerge selected polygons</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Move rel. to poly</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Poly edit</td><td><span>Not built yet</span></td></tr><tr><td>Misc</td><td>Create poly</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Delete polys</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Restore polys</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Delete 0-normal polys</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Show Removed polys</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Hide Removed polys</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Split Object</td><td><span>Not built yet</span></td></tr><tr><td>Misc</td><td>As Module</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>As Placed Obj</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Recentre Shape</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Select</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Create</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Destroy</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Sequence</td><td><span>Not built yet</span></td></tr><tr><td>Anim</td><td>Next</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Previous</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Add</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Remove</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Copy</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Change Properties</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Frame</td><td><span>Not built yet</span></td></tr><tr><td>Anim</td><td>Next</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Previous</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Add</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Remove</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Set Anim Number</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Add Polys</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Remove Polys</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Copy</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Play</td><td><span>Works</span></td></tr><tr><td>Anim</td><td>Play All</td><td><span>Works</span></td></tr><tr><td>Copy Texturing</td><td>Polygon</td><td><span>Works</span></td></tr><tr><td>Copy Texturing</td><td>Object</td><td><span>Works</span></td></tr><tr><td>Copy Texturing</td><td>From Multiple</td><td><span>Works</span></td></tr><tr><td>Copy Texturing</td><td>To Multiple</td><td><span>Works</span></td></tr><tr><td>Selection</td><td>by Polygon</td><td><span>Works</span></td></tr><tr><td>Selection</td><td>by Object</td><td><span>Works</span></td></tr><tr><td>Selection</td><td>by Element</td><td><span>Works</span></td></tr><tr><td>Selection</td><td>Rect (In or On)</td><td><span>Works</span></td></tr><tr><td>Selection</td><td>Rect (In)</td><td><span>Works</span></td></tr><tr><td>Selection</td><td>Vertex</td><td><span>Works</span></td></tr><tr><td>Selection</td><td>Invert</td><td><span>Works</span></td></tr><tr><td>Selection</td><td>Angle</td><td><span>Works</span></td></tr><tr><td>Selection</td><td>Set 'Arrow' Repeat Count</td><td><span>Works</span></td></tr><tr><td>Texture</td><td>Select</td><td><span>Works</span></td></tr><tr><td>Texture</td><td>Reset Source Rect</td><td><span>Works</span></td></tr><tr><td>Texture</td><td>Help</td><td><span>Works</span></td></tr><tr><td></td><td>Clear Selection</td><td><span>Works</span></td></tr><tr><td></td><td>Select Texture</td><td><span>Works</span></td></tr><tr><td></td><td>Select Colour</td><td><span>Not built yet</span></td></tr><tr><td>Flags</td><td>Add</td><td><span>Not built yet</span></td></tr><tr><td>Flags</td><td>No Light</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>Not Visible</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>No BFC</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>Translucency</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>Remove</td><td><span>Not built yet</span></td></tr><tr><td>Flags</td><td>No Light</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>Not Visible</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>No BFC</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>Translucency</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>View</td><td><span>Not built yet</span></td></tr><tr><td>Flags</td><td>None</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>Animation</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>No Light</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>Not Visible</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>No BFC</td><td><span>Works</span></td></tr><tr><td>Flags</td><td>Translucency</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Light Corona</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Mirror</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Light Corona</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Mirror</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Light Corona</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Mirror</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Non-Planar Quads</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Texture Across Sel</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Shift UV Coords</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Scale UV Coords</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Hide Selection</td><td><span>Works</span></td></tr><tr><td>Flags (AvP)</td><td>Hide Unselected</td><td><span>Works</span></td></tr><tr><td>Show All</td><td>Don't select</td><td><span>Works</span></td></tr><tr><td>Show All</td><td>Select</td><td><span>Works</span></td></tr><tr><td>Nodes To Corners</td><td>Clockwise</td><td><span>Not built yet</span></td></tr><tr><td>Nodes To Corners</td><td>Top Left</td><td><span>Works</span></td></tr><tr><td>Nodes To Corners</td><td>Top Right</td><td><span>Works</span></td></tr><tr><td>Nodes To Corners</td><td>Bottom Right</td><td><span>Works</span></td></tr><tr><td>Nodes To Corners</td><td>Bottom Left</td><td><span>Works</span></td></tr><tr><td>Nodes To Corners</td><td>Anti-Clockwise</td><td><span>Not built yet</span></td></tr><tr><td>Nodes To Corners</td><td>Top Left</td><td><span>Works</span></td></tr><tr><td>Nodes To Corners</td><td>Top Right</td><td><span>Works</span></td></tr><tr><td>Nodes To Corners</td><td>Bottom Right</td><td><span>Works</span></td></tr><tr><td>Nodes To Corners</td><td>Bottom Left</td><td><span>Works</span></td></tr><tr><td>Rotate Nodes</td><td>90 Texture Centre</td><td><span>Works</span></td></tr><tr><td>Rotate Nodes</td><td>180 Texture Centre</td><td><span>Works</span></td></tr><tr><td>Rotate Nodes</td><td>270 Texture Centre</td><td><span>Works</span></td></tr><tr><td>Rotate Nodes</td><td>90 Node Centre</td><td><span>Works</span></td></tr><tr><td>Rotate Nodes</td><td>180 Node Centre</td><td><span>Works</span></td></tr><tr><td>Rotate Nodes</td><td>270 Node Centre</td><td><span>Works</span></td></tr><tr><td>Rotate Nodes</td><td>X-Flip</td><td><span>Works</span></td></tr><tr><td>Rotate Nodes</td><td>Y-Flip</td><td><span>Works</span></td></tr><tr><td>Rotate Nodes</td><td>Next Texture</td><td><span>Works</span></td></tr><tr><td>Rotate Nodes</td><td>Prev Texture</td><td><span>Works</span></td></tr><tr><td>Rotate Nodes</td><td>Toggle Texture Resize</td><td><span>Works</span></td></tr><tr><td>Set Default Size</td><td>x1/4</td><td><span>Works</span></td></tr><tr><td>Set Default Size</td><td>x1/2</td><td><span>Works</span></td></tr><tr><td>Set Default Size</td><td>x1</td><td><span>Works</span></td></tr><tr><td>Set Default Size</td><td>x2</td><td><span>Works</span></td></tr><tr><td>Set Default Size</td><td>x3</td><td><span>Works</span></td></tr><tr><td>Set Default Size</td><td>Toggle Node Selection</td><td><span>Works</span></td></tr></tbody></table></div></details>

[Back to the contents](#contents)

---

## Track Editing

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe). Behaviour is traced from inteng's own code.

<img src="images/track.png" alt="Track Editing: a platform lift's track playing (an earlier build's picture)" width="1008">

A platform lift's track, played.
<ol><li value="1">The track's sections in the three views (orange); the cross is the object's place.</li><li value="2">Play Track moves the object with the game's own track code.</li></ol>

<p>Tracks: the paths moving objects (lifts, platforms) follow.</p>

> Written from a test run of this build (Windows, Direct3D 9) on <code>bunky0</code> in Stranded, a track object with 5 sections. The camera stands outside the bunker, 28 m back, so the whole path of the object is in view. Each menu row is shown lit in its menu, then what it does. Everything here is what the editor shows; none of it was played in the game.

<p>Tracks: the path a moving object follows, in sections. Each section has an end position and a time. This part opens an object's track, walks its sections, moves one's end, adds and deletes sections, plays the track, and leaves.</p>

#### Opening a track

<p>For: any change to a track starts with opening it.</p>
<ol><li>In <b>Object Placement</b>, click the object (here <code>bunky0</code>). <b>Object, Edit Track</b>.</li></ol>

<img src="images/te-open-menu.png" alt="The Object menu with Edit Track lit" width="1008">

<img src="images/te-open.png" alt="Track Editing: the bunker seen from outside, the track object green on its pad with the gizmo, the panel reading Track Edit, Section 0/5" width="1008">

Track Editing, on the first section.
<ol><li value="1">The object, green, at the end of the current section, with the gizmo.</li><li value="2">The panel: <b>Has Track</b>, <b>Track Edit</b>, <b>Section 0/5</b> (the sections count from 0).</li><li value="3">The status line: <b>Edit Track: section 1 of 5</b>.</li></ol>

#### Walking the sections

<p>For: seeing where each section ends.</p>
<ol><li>Right-click: <b>Next Section</b>. The object goes to the end of the next section, and an orange line joins the starts and ends.</li></ol>

<img src="images/te-next-menu.png" alt="The right-click list with Next Section lit: Edit Section End Position, Next Section, Previous Section, Add Section, Play Track, Properties, Sound, Start Sound, End Sound, Delete" width="1008">

<img src="images/te-next.png" alt="After Next Section: the panel reads Section 1/5 and the status line says section 2 of 5" width="1008">

After <b>Next Section</b>. The status line: <b>Next Section: section 2 of 5</b>.

<img src="images/te-next2.png" alt="After a second Next Section: the panel reads Section 2/5; the object is at the end of section 3, on the right of the bunker" width="1008">

<b>Next Section</b> again: <b>section 3 of 5</b>; the object stands at the end of section 3, outside the bunker, and a copy of its shape is drawn where the section started.

<ol start="2"><li><b>Previous Section</b> goes back.</li></ol>

<img src="images/te-prev-menu.png" alt="The right-click list with Previous Section lit" width="1008">

<img src="images/te-prev.png" alt="After Previous Section: section 2 of 5, the object at the end of section 2" width="1008">

The status line: <b>Previous Section: section 2 of 5</b>.

#### Moving a section's end

<p>For: changing where a section ends.</p>
<ol><li>On the section: <b>Edit Section End Position</b>. The end marker, a 3D cursor, can now be moved.</li></ol>

<img src="images/te-end-menu.png" alt="The right-click list with Edit Section End Position lit" width="1008">

<img src="images/te-end.png" alt="After Edit Section End Position: the panel reads Track Edit: Edit Section End and the object is at the old end" width="1008">

The status line: <b>Edit Section End Position: section 2 of 5 ends at the end marker (the 3D cursor): press F to fly it with the camera, F again to let it go, then Finish End Pos Edit</b>.

<ol start="2"><li>Press <kbd>F</kbd>: the marker flies with the camera. Move the camera; press <kbd>F</kbd> again to let it go. The status line says <b>Fly end marker: off, the marker is where it flew to</b>. The object, drawn at the end, is now where the marker was left.</li></ol>

<img src="images/te-fly.png" alt="After the flight: the green object stands far to the right of the bunker, the orange line runs to it" width="1008">

The end marker, flown to the right.

<ol start="3"><li>Right-click: <b>Finish End Pos Edit</b>. The section ends there, and the next section starts there.</li></ol>

<img src="images/te-finish-menu.png" alt="The list of Edit Section End: Edit Pivot Point, Add Section, Jump To Start, Next Section, Previous Section, Finish End Pos Edit lit" width="1008">

<img src="images/te-finish.png" alt="After Finish End Pos Edit: the orange line is straight from the bunker to the object at its new end" width="1008">

The status line: <b>Finish End Pos Edit: section 2 of 5 now ends at ... (the next section starts there)</b>, with the position in millimetres.

#### Adding a section

<ol><li>Right-click: <b>Add Section</b>. A new section is made after the current one, 5 seconds long, starting from the old end; fly its end marker and finish as above.</li></ol>

<img src="images/te-add-menu.png" alt="The right-click list with Add Section lit" width="1008">

<img src="images/te-add.png" alt="After Add Section: the panel reads Section 1/6" width="1008">

The status line: <b>Add Section: section 2 of 6 added after it, 5 seconds, from the old end: press F to fly the end marker with the camera, F again to let it go, then Finish End Pos Edit</b>. The panel now counts 6 sections.

#### Time, and the track's properties

<ol><li><b>Properties, Section</b>: the section's time in seconds.</li></ol>

<img src="images/te-props-menu.png" alt="The right-click list with Properties open: Section and Track" width="1008">

<img src="images/te-props-section.png" alt="Time for section: 5, with Ok and Cancel" width="1008">

<b>Time for section</b>, here 5 seconds. <kbd>Esc</kbd> leaves it as it was.

<ol start="2"><li><b>Properties, Track</b>: the flags of the whole track.</li></ol>

<img src="images/te-props-track-menu.png" alt="The right-click list with Properties, Track" width="1008">

<img src="images/te-props-track.png" alt="Track Properties: Loop Track, Loop back and forth, Playing at start, Use Track Smoothing, Carries riders (AvPx), the last one ticked" width="1008">

Track Properties.
<ol><li value="1"><b>Loop Track</b>, <b>Loop back and forth</b>, <b>Playing at start</b>, <b>Use Track Smoothing</b>.</li><li value="2"><b>Carries riders (AvPx)</b>, ticked for this track.</li></ol>

#### Playing the track

<ol><li>Right-click: <b>Play Track</b>. The object moves along its 5 sections with the game's own track code; the editor's Play moves the object itself.</li></ol>

<img src="images/te-play.gif" alt="Play Track: the pop-up with Play Track lit, then the green object goes from its pad out to the right and back, the camera standing still outside the bunker" width="1008">

Play Track, slowed down about 2 times. The status line first says <b>Play Track: the game's own track code moves the object along 5 sections</b>, then <b>The track has reached its end (Stop track play goes back to editing it)</b>.

<ol start="2"><li><b>Stop track play</b> (the one row of the list while it plays) goes back to editing, on the first section.</li></ol>

<img src="images/te-stop-menu.png" alt="While a track plays the list has one row, Stop track play, lit" width="1008">

<img src="images/te-stop.png" alt="After Stop track play: the object is back at its first position, the panel reads Section 0/5" width="1008">

The status line: <b>Stopped: section 1 of 5</b>.

#### Deleting a section or the track

<ol><li><b>Delete, Section</b> takes the current section away. The status line says <b>Deleted the section: section 2 of 4 is now the one shown</b>, and the panel counts 4 sections.</li></ol>

<img src="images/te-delsec-menu.png" alt="The right-click list with Delete open: Section and Track" width="1008">

<img src="images/te-delsec.png" alt="After Delete, Section: the panel reads Section 1/4" width="1008">

After <b>Delete, Section</b>.

<ol start="2"><li><b>Delete, Track</b> asks first: <b>Delete this track?</b> <b>Yes</b> takes away the object's track and its sounds, and the editor goes back to placing.</li></ol>

<img src="images/te-deltrack-menu.png" alt="The right-click list with Delete open, Section and Track" width="1008">

<img src="images/te-deltrack-ask.png" alt="Delete this track? Yes, No" width="1008">

<img src="images/te-deltrack.png" alt="After Yes: Object Placement, the object picked and red; the status line says the track and its sounds are deleted" width="1008">

After <b>Yes</b>. The status line: <b>Delete Track: the object's track and its sounds are deleted</b>. The panel says the riders are left out, because <code>bunky0</code> is no longer a track object.

#### Sounds of a track

<ol><li><b>Sound, Edit</b>, <b>Start Sound, Edit</b> and <b>End Sound, Edit</b> open inteng's <b>Sound Edit</b> window for the track's own sound, the sound at the start and the sound at the end: the wave file, inner and outer range in metres, pitch, volume, <b>Play</b>, <b>Playing at Start</b>, <b>Sound Loops</b>. <b>Delete</b> of each takes it away, and says <b>Delete Sound: the track has none</b> when it has none.</li></ol>

<img src="images/te-sound-menu.png" alt="The right-click list with Sound open: Edit and Delete" width="1008">

<img src="images/te-sound.png" alt="Sound Edit: Wav file name Not Set, Inner Range 5, Outer Range 10, Pitch 0, Volume 100, Play, Playing at Start, Sound Loops" width="1008">

Sound Edit, for a track with no sound yet.

#### The pivot, and Jump To Start

<ol><li><b>Jump To Start, This Section</b> and <b>Next Section</b> (in the list of Edit Section End Position) put the end marker at the start of a section, turned as it starts: <b>Jump To Start: the end marker is at the start of section 1, turned as it starts</b>.</li></ol>

<img src="images/te-jump-menu.png" alt="The list with Jump To Start open: This Section and Next Section" width="1008">

<img src="images/te-jump.png" alt="After Jump To Start: the marker is at the start of the section, on the pad" width="1008">

<ol start="2"><li><b>Edit Pivot Point</b>: three views of the object and the main view; click a view to place the pivot, then <b>Stop Pivot Edit</b>. <b>Move Pivot To Centre</b> puts the cursor at the object's centre.</li></ol>

<img src="images/te-pivot-menu.png" alt="The list of Edit Section End with Edit Pivot Point lit" width="1008">

<img src="images/te-pivot.png" alt="Pivot edit: the object's wireframe in three views, the pivot cross in each, the main view bottom right" width="1008">

Edit Pivot Point. The status line: <b>Edit Pivot Point: section 1 of 5: click a view to place the pivot, then Stop Pivot Edit</b>.

#### The bar

<p>The bar has <b>Mode</b> (Stop Track Edit), <b>Object</b> (Find, Move relative) and <b>Misc</b> (Keys, Move rel. to poly, Lighting, Toggle Split Screen, Toggle Gravity, Show Polygon Counts).</p>
<ol><li><b>Object, Find</b> asks for part of an object's name or its 16-digit ID.</li></ol>

<img src="images/te-find-menu.png" alt="The Object menu with Find lit" width="1008">

<img src="images/te-find.png" alt="Find: type part of an object's name, or its 16-digit ID; Enter: do it, Esc: cancel" width="1008">

<ol start="2"><li><b>Misc, Lighting</b> shades the level in its own light (<b>Gouraud: on, shaded in the level's own light</b>).</li></ol>

<img src="images/te-lighting.png" alt="The same view lit: the bunker dark, the ground red and blue by the level's lights" width="1008">

<ol start="3"><li><b>Misc, Show Polygon Counts</b> paints each room by its polygon count: here all 67 are green, under 1200.</li></ol>

<img src="images/te-counts.png" alt="Every module painted green" width="1008">

<ol start="4"><li><b>Misc, Keys</b>: the keys page opens over the screen, the same page as in Object Placement, with its section on editing track positions. A click goes back (the page says <b>Click to continue.</b>; a key does not close it): the track is still open, on the same section. <b>Toggle Split Screen</b> shows the object from three sides in three more views; the view in front of the object is inside it, so one of the four views is a plain green.</li></ol>

<img src="images/te-keys-after.png" alt="Misc, Keys on Track Editing: the keys page, Click to continue" width="1008">

The keys page on Track Editing.
 from three sides in three more views; the view in front of the object is inside it, so one of the four views is a plain green.</li></ol>

#### Leaving

<ol><li><b>Mode, Stop Track Edit</b> goes back to Object Placement, with the object picked.</li></ol>

<img src="images/te-leave-menu.png" alt="The Mode menu with Stop Track Edit lit" width="1008">

<img src="images/te-leave.png" alt="Object Placement: bunky0 picked and red, the status line says Object Placement" width="1008">

Back in Object Placement.


<details><summary><span>Every step of the run and the status line it ended on (37)</span></summary><div><table><thead><tr><th>Step</th><th>The status line after it</th></tr></thead><tbody>
<tr><td>Next Section</td><td>Next Section: section 2 of 5</td></tr>
<tr><td>Next Section again</td><td>Next Section: section 3 of 5</td></tr>
<tr><td>Previous Section</td><td>Previous Section: section 2 of 5</td></tr>
<tr><td>Next Section: section 2 of 5</td><td>Next Section: section 2 of 5</td></tr>
<tr><td>Edit Section End Position: the end marker can be flown</td><td>Edit Section End Position: section 2 of 5 ends at the end marker (the 3D cursor): press F to fly it with the camera, F again to let it go, then Finish End Pos Edit</td></tr>
<tr><td>F flies the end marker with the camera, the camera moves, F lets it go</td><td>Fly end marker: off, the marker is where it flew to (Finish End Pos Edit takes it)</td></tr>
<tr><td>Finish End Pos Edit</td><td>Finish End Pos Edit: section 2 of 5 now ends at -21903 -8709 20280 (the next section starts there)</td></tr>
<tr><td>Add Section: a new section after the first</td><td>Add Section: section 2 of 6 added after it, 5 seconds, from the old end: press F to fly the end marker with the camera, F again to let it go, then Finish End Pos Edit</td></tr>
<tr><td>Finish End Pos Edit</td><td>Finish End Pos Edit: section 2 of 6 now ends at -1902 -8709 719 (the next section starts there)</td></tr>
<tr><td>Properties, Section</td><td>Time for section (section 2 of 6)</td></tr>
<tr><td>Properties, Track</td><td>Track Properties: type the letters of the flags that are on</td></tr>
<tr><td>Play Track, from the pop-up</td><td>Play Track: the game's own track code moves the object along 5 sections</td></tr>
<tr><td>Stop track play</td><td>Stopped: section 1 of 5</td></tr>
<tr><td>Next Section</td><td>Next Section: section 2 of 5</td></tr>
<tr><td>Delete, Section</td><td>Deleted the section: section 2 of 4 is now the one shown</td></tr>
<tr><td>Delete, Track</td><td>Delete this track?</td></tr>
<tr><td>Yes: the track is deleted</td><td>Delete Track: the object's track and its sounds are deleted</td></tr>
<tr><td>Sound, Edit</td><td>Sound</td></tr>
<tr><td>Sound, Delete</td><td>Delete Sound: the track has none</td></tr>
<tr><td>Start Sound, Edit</td><td>Start Sound</td></tr>
<tr><td>Start Sound, Delete</td><td>Delete Start Sound: the track has none</td></tr>
<tr><td>End Sound, Edit</td><td>End Sound</td></tr>
<tr><td>End Sound, Delete</td><td>Delete End Sound: the track has none</td></tr>
<tr><td>Edit Section End Position</td><td>Edit Section End Position: section 1 of 5 ends at the end marker (the 3D cursor): press F to fly it with the camera, F again to let it go, then Finish End Pos Edit</td></tr>
<tr><td>Jump To Start, This Section</td><td>Jump To Start: the end marker is at the start of section 1, turned as it starts</td></tr>
<tr><td>Jump To Start, Next Section</td><td>Jump To Start: the end marker is at the start of section 2, turned as it starts</td></tr>
<tr><td>Edit Pivot Point</td><td>Edit Pivot Point: section 1 of 5: click a view to place the pivot, then Stop Pivot Edit</td></tr>
<tr><td>Move Pivot To Centre</td><td>Move Pivot To Centre: the 3D cursor is at 0 0 0</td></tr>
<tr><td>Stop Pivot Edit</td><td>Stop Pivot Edit: the object's offset from the pivot is minus the cursor (section 1 of 5)</td></tr>
<tr><td>Object &gt; Find</td><td>(no new words)</td></tr>
<tr><td>Misc &gt; Keys</td><td>(no new words)</td></tr>
<tr><td>A click closes the keys page (the page says Click to continue)</td><td>(no new words)</td></tr>
<tr><td>Misc &gt; Lighting</td><td>Gouraud: on, shaded in the level's own light</td></tr>
<tr><td>Misc &gt; Toggle Split Screen</td><td>Toggle Split Screen: on (three more views of the level 5 m from the current object, back along z, x and y; the main view is the bottom right)</td></tr>
<tr><td>Misc &gt; Toggle Split Screen, off</td><td>Toggle Split Screen: off</td></tr>
<tr><td>Misc &gt; Show Polygon Counts</td><td>Show Polygon Counts: on: 67 modules painted by polygon count: 67 green (under 1200), 0 blue (1200 up), 0 orange (1500 up), 0 red (2000 up), 0 white (no data)</td></tr>
<tr><td>Mode &gt; Stop Track Edit</td><td>Object Placement</td></tr>
</tbody></table></div></details>


[Back to the contents](#contents)

#### Making a lift's track

<p>For: the path a lift, platform or moving object follows, and how long each stretch takes.</p>
<ol><li><b>Object Placement</b>: click the object, <b>Object, Edit Track</b>.</li>
<li><b>Add Section</b>, then click in the three views to put the section's end; <b>Finish End Pos Edit</b>. The object is drawn at the
current section's end, a copy of it at the start (<kbd>O</kbd> hides the copy).</li>
<li><b>Properties, Section</b>: the section's time in seconds. <b>Sound</b>: start and end sounds (inteng's Sound Edit).</li></ol>

<img src="images/trktime.png" alt="Properties, Section: Time for section" width="1008">

Time for section.
<ol><li value="1">The section's time, in seconds.</li></ol>

<ol start="4"><li><b>Play Track</b> moves the object with the game's own track code; <b>Stop</b>. <b>Stop Track Edit</b>, then Save.</li></ol>
<p>No picture yet of a track being drawn in the three views from this build's screen tests: the one above is an earlier build's.</p>
<ul><li>Moved an object with a track in Object Placement? <kbd>Shift</kbd>+<kbd>T</kbd>: every track starts again where its object stands.</li></ul>

<img src="images/trkshift.png" alt="Shift+T in Object Placement" width="1008">

Shift+T.
<ol><li value="1">Updating track positions: each object with a track takes it to where the object now stands.</li></ol>

<ul><li><b>Pivot</b> (edit, move to centre); <b>Delete</b> (section, track).</li></ul>
<details><summary><span>Every menu item and its state</span> <span><b>52</b> work · <b>27</b> not built yet · of 79</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Stop Track Edit</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Find</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Move relative</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Keys</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Move rel. to poly</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Lighting</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Toggle Split Screen</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Toggle Gravity</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Show Polygon Counts</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Stop Track Edit</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Find</td><td><span>Works</span></td></tr><tr><td>Object</td><td>Move relative</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Keys</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Move rel. to poly</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Lighting</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Toggle Split Screen</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Toggle Gravity</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Show Polygon Counts</td><td><span>Works</span></td></tr><tr><td>Mode</td><td>Exit</td><td><span>Not built yet</span></td></tr><tr><td>Module</td><td>Acoustic type</td><td><span>Not built yet</span></td></tr><tr><td>Module</td><td>Reverb</td><td><span>Not built yet</span></td></tr><tr><td>Module</td><td>Set To Default Acoustic Type</td><td><span>Not built yet</span></td></tr><tr><td>Module</td><td>Set To Default Reverb</td><td><span>Not built yet</span></td></tr><tr><td>Default</td><td>Acoustic type</td><td><span>Not built yet</span></td></tr><tr><td>Default</td><td>Reverb</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Edit Section End Position</td><td><span>Works</span></td></tr><tr><td></td><td>Next Section</td><td><span>Works</span></td></tr><tr><td></td><td>Previous Section</td><td><span>Works</span></td></tr><tr><td></td><td>Add Section</td><td><span>Works</span></td></tr><tr><td></td><td>Play Track</td><td><span>Works</span></td></tr><tr><td>Properties</td><td>Section</td><td><span>Works</span></td></tr><tr><td>Properties</td><td>Track</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Edit</td><td><span>Works</span></td></tr><tr><td>Sound</td><td>Delete</td><td><span>Works</span></td></tr><tr><td>Start Sound</td><td>Edit</td><td><span>Works</span></td></tr><tr><td>Start Sound</td><td>Delete</td><td><span>Works</span></td></tr><tr><td>End Sound</td><td>Edit</td><td><span>Works</span></td></tr><tr><td>End Sound</td><td>Delete</td><td><span>Works</span></td></tr><tr><td>Delete</td><td>Section</td><td><span>Works</span></td></tr><tr><td>Delete</td><td>Track</td><td><span>Works</span></td></tr><tr><td></td><td>Edit Pivot Point</td><td><span>Works</span></td></tr><tr><td>Jump To Start</td><td>This Section</td><td><span>Works</span></td></tr><tr><td>Jump To Start</td><td>Next Section</td><td><span>Works</span></td></tr><tr><td>Jump To Start</td><td>Finish End Pos Edit</td><td><span>Works</span></td></tr><tr><td></td><td>Stop track play</td><td><span>Works</span></td></tr><tr><td></td><td>Move Pivot To Centre</td><td><span>Works</span></td></tr><tr><td></td><td>Stop Pivot Edit</td><td><span>Works</span></td></tr><tr><td></td><td>Play</td><td><span>Works</span></td></tr><tr><td></td><td>Stop</td><td><span>Works</span></td></tr><tr><td>Sequence</td><td>Edit sequence</td><td><span>Works</span></td></tr><tr><td>Sequence</td><td>Choose sequence</td><td><span>Works</span></td></tr><tr><td>Sequence</td><td>Add sequence</td><td><span>Works</span></td></tr><tr><td>Sequence</td><td>Delete sequence</td><td><span>Works</span></td></tr><tr><td>Sounds</td><td>Edit</td><td><span>Works</span></td></tr><tr><td>Sounds</td><td>Add</td><td><span>Works</span></td></tr><tr><td>Sounds</td><td>Remove</td><td><span>Works</span></td></tr><tr><td>Sound Timing</td><td>Edit</td><td><span>Works</span></td></tr><tr><td>Sound Timing</td><td>Add</td><td><span>Works</span></td></tr><tr><td>Sound Timing</td><td>Remove</td><td><span>Works</span></td></tr><tr><td></td><td>Add After</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Add Before</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Add Branch</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Add After</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Add Before</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Create Event</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Use Start Orientation</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Use End Orientation</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Snap To Dummy</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Set Time To Next Point</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Change Time</td><td><span>Not built yet</span></td></tr><tr><td></td><td>1: MinX Track</td><td><span>Not built yet</span></td></tr><tr><td></td><td>2: MinY Track</td><td><span>Not built yet</span></td></tr><tr><td></td><td>3: MinZ Track</td><td><span>Not built yet</span></td></tr><tr><td></td><td>4: MaxX Track</td><td><span>Not built yet</span></td></tr><tr><td></td><td>5: MaxY Track</td><td><span>Not built yet</span></td></tr><tr><td></td><td>6: MaxZ Track</td><td><span>Not built yet</span></td></tr><tr><td></td><td>7: Secret Track</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Trigger Volume</td><td><span>Not built yet</span></td></tr><tr><td></td><td>Toggle 'Only Trigger On Exit'</td><td><span>Not built yet</span></td></tr></tbody></table></div></details>

[Back to the contents](#contents)

---

## Shape Mode

> Written from test runs of this build (Windows, Direct3D 9) on the object <code>bunky0</code> in Stranded, cut into 50 pieces.
> Each menu row is shown lit in its menu, then what it does. The gizmo animation is from a test run on Linux (OpenGL).

<p>Shape Mode: how a placed object breaks. You can see the pieces it has, cut its shape into new pieces, move and turn them, play
the break as the game does, and put the new pieces into the level.</p>

#### Opening Shape Mode

<p>For: an object that breaks, such as one of the game's inanimate objects or a destroyable track object.</p>
<ol><li><b>Object Placement</b>: find the object in the level (here <code>bunky0</code>).</li></ol>

<img src="images/shapemode-before-pick.png" alt="Object Placement: bunky0 in the level, before the click" width="1008">

Object Placement, before the click: nothing is selected.

<ol start="2"><li>Click the object. It is drawn red, and the panels name it.</li></ol>

<img src="images/shapemode-world.png" alt="Object Placement: bunky0 after a click on it, drawn red, with its name in the panel" width="1008">

After a click on <code>bunky0</code>.
<ol><li value="1">The selected object is drawn red, with the gizmo on it.</li><li value="2">The panels name it and say what it is: a track object that can be destroyed.</li><li value="3">The status line says an object was picked.</li></ol>

<ol start="3"><li>Right-click, then <b>Shape Mode</b>, the last row of the menu.</li></ol>

<img src="images/shapemode-rightclick.png" alt="Object Placement: the right-click menu on bunky0, with Shape Mode lit under the pointer" width="1008">

The right-click menu, with the pointer on <b>Shape Mode</b>.
<ol><li value="1">The Create rows, as for any right click in Object Placement.</li><li value="2"><b>Shape Mode</b>, the last row, is there when a placed object is selected.</li></ol>
<p>The menu opens wherever you right-click, on the object or away from it.</p>

<ol start="4"><li>The object is shown alone. Drag with the right mouse button to turn the camera round it; <kbd>A</kbd> moves nearer, <kbd>Z</kbd> farther.</li></ol>

<img src="images/shapemode-open.png" alt="Shape Mode: bunky0 alone, with its polygons and pieces in the status line" width="1008">

Shape Mode on <code>bunky0</code>.
<ol><li value="1">The object alone, without the level around it.</li><li value="2">The status line: its polygons, its strategy, and the pieces it already has (52).</li></ol>

#### Cutting the shape into pieces

<p>For: new pieces for a shape, cut with straight planes (auto-frag).</p>
<ol><li><b>Shape, Slice the shape...</b></li></ol>

<img src="images/shapemode-menu-slice.png" alt="Shape Mode: the Slice the shape... row lit in its menu" width="1008">

<ol start="2"><li>Change the number of <b>Pieces</b> (highlighted in the picture). It is 8 by default; for a larger shape like this one, the example raises it to 50.</li>
<li>Tick <b>Close an open shape's cuts too</b> (see why below).</li>
<li>Press <b>Slice</b>. The window says what the slice made and gives its warnings. Then <b>Close</b>.</li></ol>

<img src="images/shapemode-slicer.png" alt="Shape Mode: the slicer's window after Slice, with 50 highlighted in Pieces and what the slice made" width="1008">

The slicer's window after Slice.
<ol><li value="1"><b>Pieces</b>, highlighted, then the seed, how far off centre a cut may go, and the thinnest piece allowed. The same numbers and seed always give the same pieces; <b>Another seed</b> tries other planes.</li><li value="2">Close each cut with caps fills each cut where the shape is solid; the box under it also fills cuts through an open shape.</li><li value="3">What the slice made, and its warnings.</li></ol>

<img src="images/shapemode-cuts.png" alt="Shape Mode: the cut lines, yellow on the shape" width="1008">

The cut lines, yellow on the shape.

<p><b>Why the example ticks "Close an open shape's cuts too".</b> This shape is open: its walls have no thickness, so a cut leaves a
hole, and each piece is a hollow shell you can see into as it flies. With the box ticked, the slicer fills each cut's outline
wherever the shape has material there, and the pieces look solid.</p>
<p>The box is off by default because closing costs polygons. On this shape, 50 pieces come to 1,242 polygons with the box off and
2,156 with it on; 1,013 of those are the caps. Rebellion's own breaking shapes leave their cuts open for the same reason, to save
polygons: the stock game's pieces have about 12 polygons each, and 60 at the most. The slicer warns when pieces go over that, as it
does here (10 of the 50, the largest with 170). Not every cut can be closed: here 27 of the 46 were, and the window says which were
left open and why.</p>

#### Seeing the new pieces

<p><b>Shape, Show the new pieces</b> pulls the new pieces apart a little so you can see them. The same row again goes back to the whole shape.</p>

<img src="images/shapemode-menu-shownew.png" alt="Shape Mode: the Show the new pieces row lit in its menu" width="1008">

<img src="images/shapemode-pieces.png" alt="Shape Mode: the 50 new pieces, pulled apart a little" width="1008">

The new pieces, pulled apart a little.

#### Moving and turning a piece (the gizmo)

<ol><li><b>Shape, Edit the pieces (gizmo)</b>.</li></ol>

<img src="images/shapemode-menu-gizmo.png" alt="Shape Mode: the Edit the pieces (gizmo) row lit in its menu" width="1008">

<ol start="2"><li>Click a piece to pick it. The gizmo appears on it.</li>
<li>Drag an arrow to move the piece, or a ring to turn it. Hold <kbd>Shift</kbd> while dragging to snap the turn to 15 degrees;
<kbd>Esc</kbd> gives up a drag.</li></ol>
<p>Nothing is written before Apply. If you leave Shape Mode with new pieces not applied, it asks first: Apply, Leave out (they are
thrown away) or Go back.</p>

<img src="images/shapemode-turn.gif" alt="Shape Mode: a picked piece moved up and to the side with the gizmo's arrows, turned 30 degrees on two rings, then turned and moved back" width="1008">

A picked piece moved up and to the side with the arrows, turned 30 degrees on two rings, then put back.

<p><b>What the gizmo sets: where the piece starts, and how it is turned, when the object breaks.</b> The arrows set the piece's
place, measured from the object's centre; the rings turn the piece itself. When the object breaks, the game puts each piece at its
place, turned as you left it, then pushes it outward and a little up, spins it, and gravity does the rest. A piece with no place set
starts at a random spot inside the object.</p>

#### Playing the break

<ol><li><kbd>P</kbd>, or <b>Shape, Play the break (P)</b>.</li></ol>

<img src="images/shapemode-menu-play.png" alt="Shape Mode: the Play the break (P) row lit in its menu" width="1008">

<ol start="2"><li>The object breaks the way the game breaks it, in its room, with its explosion and the game's own physics. If you have sliced the
shape, the new pieces play as a trial.</li>
<li>Afterwards everything is as it was. A window says what the game would also do in the level; click <b>OK</b>.</li></ol>

<img src="images/shapemode-break.gif" alt="Shape Mode: bunky0 with the cut lines of its 50 closed pieces, then Play breaking it in its room" width="1008">

The break, played: the shape with the cut lines of its 50 pieces, cuts closed, then the pieces flying in the object's room.

<p>That is the basic path: pick the object, slice it, look at the pieces, move one, and play the break. The rest of the menu follows.</p>

#### Putting the new pieces into the level

<ol><li><b>Shape, Apply the new pieces...</b> It asks first.</li></ol>

<img src="images/shapemode-menu-apply.png" alt="Shape Mode: the Apply the new pieces... row lit in its menu" width="1008">

<img src="images/shapemode-apply.png" alt="Shape Mode: the Apply question" width="1008">

The Apply question.

<ol start="2"><li><b>Apply</b>. The new pieces replace the pieces the shape had (here 52), for every object that uses that shape.</li></ol>

<img src="images/shapemode-applied.png" alt="Shape Mode: after Apply, the status line says 50 pieces were written in place of its 52" width="1008">

After Apply: the status line says the 50 pieces were written in place of the 52.

<p>An outside shape is one whose file is not in the shape folder. For an outside shape, the level remembers the new pieces in its
AvPx block, which the stock game ignores, and no shape file is written.</p>

#### Deleting a piece

<p><b>Shape, Delete the picked piece</b> takes the picked piece out of the new pieces; the <kbd>Delete</kbd> key does the same.</p>

<img src="images/shapemode-menu-delete.png" alt="Shape Mode: the Delete the picked piece row lit in its menu" width="1008">

<img src="images/shapemode-deleted.png" alt="Shape Mode: the shape with a hole where the deleted piece was" width="1008">

The piece is gone: 49 pieces left. Leaving Shape Mode without applying brings it back.

#### Looking at the shape and the pieces it has

<p>For: seeing what the object already breaks into, before you change anything. None of these rows changes the level.</p>

<p><b>Shape, Reset the view</b> puts the camera back to the starting view of the shape.</p>

<img src="images/shapemode-menu-reset.png" alt="Shape Mode: the Reset the view row lit in its menu" width="1008">

<p><b>Shape, Show the pieces in place</b> switches between the whole shape and the pieces it already has, each at its own place. On
this object the 52 pieces sit exactly where the shape is, so the picture does not change; the status line says they are shown.</p>

<img src="images/shapemode-menu-inplace.png" alt="Shape Mode: the Show the pieces in place row lit in its menu" width="1008">

<p><b>Shape, Textures</b> swaps the textures for flat tints, so each piece can be told apart. The same row brings the textures back.</p>

<img src="images/shapemode-menu-textures.png" alt="Shape Mode: the Textures row lit in its menu" width="1008">

<img src="images/shapemode-tints.png" alt="Shape Mode: textures off, each piece in its own flat tint" width="1008">

Textures off: each piece in its own tint.

<p><b>To turn the textures back on, choose Shape, Textures again.</b> Do that before you go on. The next few pictures here were taken with the textures still off, so the shape shows in flat tints.</p>

<p><b>Shape, Pieces...</b> opens the list of the shape's own pieces: how many, at how many places, and how many differ. Pick one in
the list to light it on the shape.</p>

<img src="images/shapemode-menu-pieces.png" alt="Shape Mode: the Pieces... row lit in its menu" width="1008">

<img src="images/shapemode-pieces-window.png" alt="Shape Mode: the window of the shape's own pieces" width="1008">

The shape's own pieces: 52 pieces, 52 places, one at each.

<p><b>Shape, Display overlapping shapes</b> draws pieces that share one place side by side instead of on top of each other. Nothing
moves on this object, because each of its pieces has a place of its own.</p>

<img src="images/shapemode-menu-overlap.png" alt="Shape Mode: the Display overlapping shapes row lit in its menu" width="1008">

#### Taking pieces out, and undoing

<p><b>Shape, Remove the pieces...</b> asks first, then takes the shape's own pieces out of the level, so the object breaks with no
pieces. It affects every object that uses that shape. <b>Cancel</b> leaves the level as it was.</p>

<img src="images/shapemode-menu-remove.png" alt="Shape Mode: the Remove the pieces... row lit in its menu" width="1008">

<img src="images/shapemode-remove.png" alt="Shape Mode: the Remove question" width="1008">

The Remove question.

<p><b>Shape, Put the applied pieces back</b> undoes the last Apply or Remove, as long as nothing else has changed since. The status
line says the level is as it was before them.</p>

<img src="images/shapemode-menu-putback.png" alt="Shape Mode: the Put the applied pieces back row lit in its menu" width="1008">

#### Leaving, saving and help

<p><b>Mode, Exit</b> goes back to Object Placement. Then save there with <b>Mode, Save</b> (see <a href="#saving">Saving</a>).</p>

<img src="images/shapemode-menu-exit.png" alt="Shape Mode: the Exit row lit in its menu" width="1008">

<img src="images/shapemode-menu-save.png" alt="Shape Mode: the Save row lit in its menu" width="1008">

<p><b>Mode, Help</b> lists every row of the Shape menu, what it does, and whether it changes the level.</p>

<img src="images/shapemode-menu-help.png" alt="Shape Mode: the Help row lit in its menu" width="1008">

<img src="images/shapemode-help.png" alt="Shape Mode: the help window, the first of its three pages" width="1008">

Help: every row, what it does, and whether it changes the level.

<table><thead><tr><th>Key / mouse</th><th>What it does</th></tr></thead><tbody>
<tr><td>Right mouse, drag</td><td>Turns the camera round the shape</td></tr>
<tr><td><kbd>A</kbd> / <kbd>Z</kbd></td><td>Camera nearer / farther</td></tr>
<tr><td><kbd>P</kbd></td><td>Plays the break</td></tr>
<tr><td>Click a piece (gizmo on)</td><td>Picks it</td></tr>
<tr><td><kbd>Shift</kbd> while dragging a ring</td><td>Snaps the turn to 15 degrees</td></tr>
<tr><td><kbd>Esc</kbd></td><td>Gives up a drag</td></tr>
<tr><td><kbd>Delete</kbd></td><td>Deletes the picked piece</td></tr>
</tbody></table>

<details><summary><span>Every item of the Shape menu</span></summary><div><table><thead><tr><th>Item</th><th>What it does</th><th>Changes the level</th></tr></thead><tbody>
<tr><td>Reset the view</td><td>Puts the camera back to the starting view of the shape.</td><td>No</td></tr>
<tr><td>Show the pieces in place</td><td>Switches between the whole shape and the pieces it already has in the level, each at its own place.</td><td>No</td></tr>
<tr><td>Slice the shape...</td><td>Opens the slicer's window, where you set how the shape is cut. The cut lines are drawn on the shape. The same numbers and seed always give the same pieces.</td><td>No</td></tr>
<tr><td>Show the new pieces</td><td>Switches between the shape and the slicer's new pieces, pulled apart a little so you can see them.</td><td>No</td></tr>
<tr><td>Textures</td><td>Textures on, or flat tints so each piece can be told apart.</td><td>No</td></tr>
<tr><td>Pieces...</td><td>The list of the shape's own pieces: how many, at how many places, how many share one place, repeated sets. Clicking a row lights that piece.</td><td>No</td></tr>
<tr><td>Display overlapping shapes</td><td>Pieces that share one place are drawn side by side instead of on top of each other.</td><td>No</td></tr>
<tr><td>Play the break (P)</td><td>Breaks the object as the game does, in its room, with its explosion and the game's own physics. Works on the game's inanimate objects and on destroyable track objects. If you have sliced, it plays the new pieces as a trial. Afterwards everything is as it was.</td><td>No</td></tr>
<tr><td>Apply the new pieces...</td><td>Asks first, then writes the slicer's pieces into the level as the shape's own. It replaces any pieces or fragment type the shape had, and affects every object using that shape.</td><td>Yes</td></tr>
<tr><td>Remove the pieces...</td><td>Asks first, then takes the shape's own pieces (or its link to a fragment type) out of the level. The object then breaks with no pieces. It affects every object using that shape.</td><td>Yes</td></tr>
<tr><td>Put the applied pieces back</td><td>Undoes the last Apply or Remove, while nothing else was changed since.</td><td>Yes (undo)</td></tr>
<tr><td>Edit the pieces (gizmo)</td><td>Click a piece to pick it; arrows move its place, rings turn it (Shift snaps to 15 degrees), Esc gives up a drag. Works on the shape's own pieces and on sliced ones.</td><td>No, until Apply</td></tr>
<tr><td>Delete the picked piece</td><td>Deletes the piece you picked with the gizmo (the Delete key does the same).</td><td>No, until Apply</td></tr>
</tbody></table></div></details>

[Back to the contents](#contents)

---

## Video

> Written from a test run of this build (Windows, Direct3D 9; the editor of main at 5ba9aab17e). The videos in the pictures are short test clips made by a test tool (a plain colour that changes, with a 440 Hz tone), so the pictures show the controls and the words, not a film. The test run is silent, so no sound was heard. Load &gt; Browse... opens a window of Windows' own and was not pressed (said below).

<p>Video: makes one of the game's message films from a video of your own. You bring in a video, choose how it fits the game's small picture (128 wide, 96 high), cut its start and its end, set its sound, preview what the game will play, and save it under a message number. The film is written to <code>FMVs\message&lt;number&gt;.smk</code> in the game's folder, and the level is not touched.</p>

#### Opening Video mode

<p>For: making a message film.</p>
<ol><li>In <b>Construction</b>, <b>Mode</b>, <b>Video</b>.</li></ol>

<img src="images/vid-mode-menu.png" alt="Construction: the Mode menu open with Video lit, between Hierarchy and Sky Map" width="1008">

The <b>Mode</b> menu with <b>Video</b> lit.

<img src="images/vid-empty.png" alt="Video: a black screen with the words Drag and drop a video (.mp4, .mkv, .mov, ...) or use Load -> Browse, and Video on the status line" width="1008">

Video, with no video yet.
<ol><li value="1">The view is black, with the words <b>Drag and drop a video (.mp4, .mkv, .mov, ...) or use Load -&gt; Browse</b>.</li><li value="2">The status line says <b>Video</b>.</li></ol>

#### The bar

<p>The bar has two titles only, <b>Load</b> and <b>Mode</b>, and each holds one row: <b>Load</b> &gt; <b>Browse...</b> and <b>Mode</b> &gt; <b>Exit</b>. Everything else is a button on the screen under the video (below). A one-row title does not open a list: its row is the title.</p>

<img src="images/vid-bar.png" alt="Video: the bar reads Load and Mode, with the black screen and its words under it" width="1008">

The bar of Video. <b>Browse...</b> opens Windows' own Open dialog for one video, and it takes the same videos a drop does. That dialog is a window of Windows, not of the editor, and a test run cannot answer it, so it was not pressed here: this page brings the video in by dropping it.

#### Bringing a video in

<p>For: any video you have, one at a time.</p>
<ol><li>Drag one video file onto the editor's window.</li></ol>

<p>What is not taken is said on the status line, and nothing is read.</p>

<img src="images/vid-refuse-level.png" alt="Video: still empty; the status line says Not taken: Genshd1.RIF is not a video the editor takes, and lists the types it takes" width="1008">

A level file dropped. The status line: <b>Not taken: Genshd1.RIF is not a video the editor takes (.mp4, .m4v, .mov, .mkv, .webm, .avi, .wmv, .mpg, .mpeg, .vob, .ts, .m2ts, .3gp)</b>.

<img src="images/vid-refuse-two.png" alt="Video: still empty; the status line says Not taken: one video at a time (2 files were dropped)" width="1008">

Two files at once: <b>Not taken: one video at a time (2 files were dropped)</b>.

<p>A video that takes a while to read shows a big <b>Loading N%</b> with a <b>Cancel</b> button under it. <b>Cancel</b> lets it go and the screen is empty again.</p>

<img src="images/vid-loading.png" alt="Video: a big Loading 11% in the middle, a Cancel button at the foot, and Loading slow.mp4 on the status line" width="1008">

Reading a 2 minute video: <b>Loading 11%</b>, <b>Cancel</b>, and the status line <b>Loading slow.mp4</b>. (The code also refuses a second drop while one is being read, with the words <b>Not taken: the video before it is still being read or made</b>: from its own test, not run for this page.)

<img src="images/vid-loaded.png" alt="Video: the red picture of the clip in a white frame with black bars above and below, four lines of words at the top, and a row of eleven buttons at the foot" width="1008">

A video read.
<ol><li value="1">The words at the top, four lines: the file, its size, its length and whether it has sound (<b>clip.mp4: 320 x 180, 6 s, with sound</b>); how it fits (<b>fit: all of 320 x 180 into 128 x 72, black bars above and below</b>); the part used (<b>from 0 s to 6 s: 6 s, 90 frames</b>); the volume (<b>Volume: AvP's level</b>).</li><li value="2">The video's picture inside a white frame: the frame is what becomes the game's 128 x 96.</li><li value="3">The buttons at the foot: <b>Fit</b>, <b>Crop</b>, <b>Expand</b>, <b>Start-</b>, <b>Start+</b>, <b>End-</b>, <b>End+</b>, <b>Volume-</b>, <b>Volume+</b>, <b>Preview</b>, <b>Save</b>.</li></ol>

#### Fit, Crop, Expand

<p>For: choosing how the video's picture goes into the game's 128 x 96. A video that is not 4 to 3 opens on <b>Fit</b>.</p>
<ol><li>Click <b>Crop</b>: the middle of the picture fills the frame, and the rest is cut off.</li></ol>

<img src="images/vid-crop.png" alt="Video: crop; the red picture is wider than the white frame, and the frame holds its middle" width="1008">

After <b>Crop</b>. The words: <b>crop: the middle 240 x 180 of 320 x 180 becomes 128 x 96</b>. The frame is drawn over the middle, and the picture goes on outside it to show what is lost.
<ol><li>Click <b>Expand</b>: all of the picture is stretched to fill the frame.</li></ol>

<img src="images/vid-expand.png" alt="Video: expand; the red picture fills the white frame" width="1008">

After <b>Expand</b>: <b>expand: all of 320 x 180 stretched to 128 x 96</b>.
<ol><li>Click <b>Fit</b>: all of the picture, in proportion, with black bars where it does not reach.</li></ol>

<img src="images/vid-fit.png" alt="Video: fit; the red picture with black bars above and below inside the white frame" width="1008">

After <b>Fit</b>: <b>fit: all of 320 x 180 into 128 x 72, black bars above and below</b>.

<p>The same <b>Fit</b> for other shapes: a 4 to 3 video fills the frame; a tall one has bars at the sides.</p>

<img src="images/vid-43.png" alt="Video: a 320 by 240 clip fills the white frame; the words say fit: all of 320 x 240 fills 128 x 96" width="1008">

<b>a43.mp4: 320 x 240</b>: <b>fit: all of 320 x 240 fills 128 x 96</b>.

<img src="images/vid-tall.png" alt="Video: a 180 by 320 clip as a narrow red band in the middle of the white frame, black bars at the sides" width="1008">

<b>tall.mp4: 180 x 320</b>: <b>fit: all of 180 x 320 into 54 x 96, black bars at the sides</b>.

<img src="images/vid-quiet.png" alt="Video: a clip with no sound; the first line says quiet.mp4: 320 x 180, 6 s, no sound" width="1008">

A video with no sound says so: <b>quiet.mp4: 320 x 180, 6 s, no sound</b>. The volume line and buttons are still there.

#### Cutting the start and the end

<p>For: keeping only the part you want. Each click moves a cut by half a second.</p>
<ol><li>Click <b>Start+</b> (twice): the start moves to 1 s.</li></ol>

<img src="images/vid-cut-start.png" alt="Video: the third line of words reads from 1 s to 6 s: 5 s, 75 frames; the status line says Cut: from 1 s to 6 s: 5 s, 75 frames" width="1008">

After two clicks on <b>Start+</b>: <b>from 1 s to 6 s: 5 s, 75 frames</b>. The status line says the same: <b>Cut: from 1 s to 6 s: 5 s, 75 frames</b>.
<ol><li>Click <b>End-</b> (four times): the end moves back to 4 s.</li></ol>

<img src="images/vid-cut.png" alt="Video: from 1 s to 4 s: 3 s, 45 frames" width="1008">

<b>from 1 s to 4 s: 3 s, 45 frames</b>. <b>Start-</b> and <b>End+</b> move the cuts the other way (to 0.5 s and 4.5 s in the run); the game's films play at 15 frames a second, which is why 3 s is 45 frames.

#### The volume

<p>For: a film that is too quiet or too loud. The volume starts at <b>AvP's level</b>, and each click on <b>Volume+</b> or <b>Volume-</b> is 3 dB.</p>

<img src="images/vid-volume-6.png" alt="Video: the fourth line reads Volume: AvP's level +6 dB; the status line says the same" width="1008">

After two clicks on <b>Volume+</b>: <b>Volume: AvP's level +6 dB</b>.

<img src="images/vid-volume-3.png" alt="Video: Volume: AvP's level +3 dB" width="1008">

After one on <b>Volume-</b>: <b>Volume: AvP's level +3 dB</b>.

#### Preview

<p>For: seeing, before you save, what the game will play. The film is made as it would be saved, in a scratch place, and played by the game's own decoder.</p>
<ol><li>Click <b>Preview</b>.</li></ol>

<img src="images/vid-preview.png" alt="Video: the film playing in the middle of the screen; the Preview button now reads Stop; the status line says Previewing what the game will play: SMK2 128 x 96, 45 frames at 15 fps (3 s), 22050 Hz 8-bit mono" width="1008">

Preview running. The film plays in the picture's place; <b>Preview</b> reads <b>Stop</b> while it plays. The status line: <b>Previewing what the game will play: SMK2 128 x 96, 45 frames at 15 fps (3 s), 22050 Hz 8-bit mono</b>. That line is the film the game would get: its size, its frames, its rate and its sound.

#### Saving

<p>For: making the film the game plays for a message.</p>
<ol><li>Click <b>Save</b>. A form asks for the message number.</li></ol>

<img src="images/vid-save-form.png" alt="Video: the Save video form: Message number (its film is FMVs\message<number>.smk), a list showing 2: free, and Ok and Cancel" width="1008">

The <b>Save video</b> form: <b>Message number (its film is FMVs\message&lt;number&gt;.smk)</b>, a list of the numbers (<b>2: free</b>, the first free one, in this run) and <b>Ok</b>, <b>Cancel</b>. The film's number is the message's number: a message that plays film N plays this one.
<ol><li>Choose a number from the list, then <b>Ok</b>.</li></ol>

<img src="images/vid-saved.png" alt="Video: after Save; the status line says Saved FMVs\message417.smk, checked: 45 frames and 3 s of sound read back whole" width="1008">

Saved. The status line: <b>Saved FMVs\message417.smk, checked: 45 frames and 3 s of sound read back whole: SMK2 128 x 96, 45 frames at 15 fps (3 s), 22050 Hz 8-bit mono</b>. The editor reads the film back before it says so.

<p>A number that already has a film asks first, and never writes over it without a Yes.</p>

<img src="images/vid-replace.png" alt="Video: a box reading FMVs\message417.smk is there already: replace it with this video? with Yes and No" width="1008">

<b>FMVs\message417.smk is there already: replace it with this video?</b> (For a number a stock level plays, the question says so too: from the code's own test, not run for this page.)

<img src="images/vid-kept.png" alt="Video: after No; the status line says Not saved: FMVs\message417.smk kept as it was" width="1008">

After <b>No</b>: <b>Not saved: FMVs\message417.smk kept as it was</b>. A number the game does not play is refused:

<img src="images/vid-bad-number.png" alt="Video: the status line says Not saved: 451: not a number the game plays (1 to 450)" width="1008">

<b>Not saved: 451: not a number the game plays (1 to 450)</b>.

#### Leaving Video mode

<p>For: going back to the level.</p>
<ol><li><b>Mode</b>, <b>Exit</b>. The video is let go and the hub is shown again. Video never touched the level, so nothing is asked about saving it.</li></ol>

<img src="images/vid-exit.png" alt="Construction again: the level seen from outside, with the frame rate and polygon count at the top" width="1008">

Construction again: the level, with the hub's lines at the top left.

#### Every row and button once, by its words

<p>Each from the run, in order. The words are the status line unless it says "second line" (the lines at the top of the video's picture).</p>

<table>
<tr><td><b>Mode &gt; Video</b> (from Construction)</td><td>Video</td></tr>
<tr><td><b>Load &gt; Browse...</b></td><td>not pressed in the run (Windows' own dialog); its words are the same as a drop's</td></tr>
<tr><td>a level file dropped</td><td>Not taken: Genshd1.RIF is not a video the editor takes (.mp4, .m4v, .mov, .mkv, .webm, .avi, .wmv, .mpg, .mpeg, .vob, .ts, .m2ts, .3gp)</td></tr>
<tr><td>two files dropped</td><td>Not taken: one video at a time (2 files were dropped)</td></tr>
<tr><td>a video being read</td><td>Loading slow.mp4 (the screen: Loading N%, Cancel)</td></tr>
<tr><td><b>Cancel</b></td><td>the empty screen again</td></tr>
<tr><td>a video read</td><td>clip.mp4: 320 x 180, 6 s, with sound</td></tr>
<tr><td><b>Fit</b></td><td>fit: all of 320 x 180 into 128 x 72, black bars above and below</td></tr>
<tr><td><b>Crop</b></td><td>crop: the middle 240 x 180 of 320 x 180 becomes 128 x 96</td></tr>
<tr><td><b>Expand</b></td><td>expand: all of 320 x 180 stretched to 128 x 96</td></tr>
<tr><td><b>Start+</b>, twice</td><td>Cut: from 1 s to 6 s: 5 s, 75 frames</td></tr>
<tr><td><b>End-</b>, four times</td><td>Cut: from 1 s to 4 s: 3 s, 45 frames</td></tr>
<tr><td><b>Start-</b>, then <b>End+</b></td><td>second line: from 0.5 s to 4 s, then from 0.5 s to 4.5 s</td></tr>
<tr><td><b>Volume+</b>, twice</td><td>Volume: AvP's level +6 dB</td></tr>
<tr><td><b>Volume-</b></td><td>Volume: AvP's level +3 dB</td></tr>
<tr><td><b>Preview</b></td><td>Previewing what the game will play: SMK2 128 x 96, 45 frames at 15 fps (3 s), 22050 Hz 8-bit mono (the button reads <b>Stop</b>)</td></tr>
<tr><td><b>Save</b>, a free number, <b>Ok</b></td><td>Saved FMVs\message417.smk, checked: 45 frames and 3 s of sound read back whole: SMK2 128 x 96, 45 frames at 15 fps (3 s), 22050 Hz 8-bit mono</td></tr>
<tr><td><b>Save</b>, a number that is there, <b>No</b></td><td>Not saved: FMVs\message417.smk kept as it was</td></tr>
<tr><td><b>Save</b>, 451</td><td>Not saved: 451: not a number the game plays (1 to 450)</td></tr>
<tr><td><b>Mode &gt; Exit</b></td><td>back in Construction, the level shown again</td></tr>
</table>

#### What this page does not show

<ul><li>Windows' own Open dialog (Load &gt; Browse...) and a real person's video: the test clips are plain colours. The same limits and the same words apply to a real video; this run read only the five test clips.</li><li>The sound: the run is silent by design, so only the words about it are shown.</li><li>The film in the game: Strategy's Message window lists and plays a saved film, and is Strategy Data's page.</li></ul>

---

## Sky Map

> Written from a test run of this build (main, Windows, a copy of Stranded, hidden), entered the way a map maker does: from the hub, **Mode > Sky Map**. Every picture is from that run. Each menu row is shown lit in its menu, then what it does. Everything here is what the editor shows; none of it was played in the game.

<p>Sky Map: the level's own star system. Its star or two, its planets and moons, which planet the map stands on (the home) and where on it, the clock that runs the sky, and the level's own sun. You edit them on a picture of their orbits, and see the sky from the ground in a small screen inside the mode.</p>

#### Opening Sky Map on a level with no star system

<p>For: a level that has none yet. Stranded has no star system of its own, so Sky Map opens on a draft.</p>
<ol><li>From the hub, the bar's <b>Mode</b> menu: <b>Sky Map</b>.</li></ol>

<img src="images/sm-hub-menu.png" alt="The hub's Mode menu with Sky Map lit" width="800">

The row, lit.

<ol start="2"><li>Sky Map opens on the orbits, looking down on the middle of the system, where one star stands. The small screen at the bottom right is the view from the ground.</li></ol>

<img src="images/sm-draft.png" alt="Sky Map on a draft: one star in the middle of the picture; the words top left say it is a draft" width="1008">

The draft.
<ol><li value="1">The words top left: <b>A DRAFT, NOT IN THE LEVEL YET: the game reads a system only with a planet for the map to stand on.</b> and <b>Right-click on the orbits: Add a planet (it goes round the star, or the binary, and is the home), Add a star, Edit, Remove.</b> <b>W: the level.</b></li><li value="2">The small screen: <b>FROM THE GROUND, hour 0.0</b>, <b>aimed at nothing yet</b>.</li></ol>

#### Adding a planet: the home

<p>For: the first planet. A star alone is a draft; the first planet makes it a system, and the map stands on it.</p>
<ol><li>Right-click the star. The pop-up has <b>Add a star</b>, <b>Add a planet</b>, <b>Add a moon</b>, <b>Edit STAR 1</b>, <b>Remove STAR 1</b>, <b>Set home</b>, <b>Add a shape...</b> and <b>Edit a ship...</b>. Rows that do nothing here are dim (no planet is picked, so no moon; no home to set on a star). Pick <b>Add a planet</b>.</li></ol>

<img src="images/sm-star-popup.png" alt="The pop-up on the star with Add a planet lit" width="800">

The row, lit.

<ol start="2"><li>The planet goes round the star, and the map stands on it.</li></ol>

<img src="images/sm-planet-added.png" alt="Sky Map with the first planet on its orbit, its label HOME: PLANET 2" width="1008">

The first planet.
<ol><li value="1">The status line: <b>Sky Map: PLANET 2 added round STAR 1, 149598 thousand km out; the map stands on it (home); save with Mode &gt; Exit, Yes</b>.</li><li value="2">The planet is labelled <b>HOME: PLANET 2</b>.</li></ol>

#### Adding another planet, and moving it

<p>For: a second planet. Right-click anywhere on the orbits.</p>
<ol><li>Right-click the first planet to pick it: <b>Sky Map: PLANET 2 selected: the camera goes round it (a single click turns the ground view to a body)</b>. Its pop-up has <b>Remove PLANET 2</b> dim: the map stands on it, so it cannot go.</li></ol>

<img src="images/sm-home-popup.png" alt="The pop-up on the home planet with Remove PLANET 2 dim" width="800">

The pop-up on the home.

<ol start="2"><li>Right-click again, <b>Add a planet</b>: a second planet, farther out.</li></ol>

<img src="images/sm-planet2-added.png" alt="Sky Map with two planets on two orbits" width="1008">

The second planet.
<ol><li value="1">The status line: <b>Sky Map: PLANET 3 added round STAR 1, 239357 thousand km out; save with Mode &gt; Exit, Yes</b>. It is not the home.</li></ol>

<ol start="3"><li>Drag a planet (not the home) along its orbit with the left button. The status line says where it is on the orbit.</li></ol>

<img src="images/sm-drag.png" alt="After the drag: the second planet at another place on its orbit, its grips shown" width="1008">

The planet dragged.
<ol><li value="1">The status line: <b>Sky Map: body dragged: mean anomaly 282.84</b>.</li><li value="2">The grips of the picked planet: periapsis and apoapsis (amber), the nodes AN and DN and the tilt (cyan), as the words top left say. <kbd>Esc</kbd> gives a drag up.</li></ol>

#### Changing a planet's size and orbit

<p>For: a planet's numbers.</p>
<ol><li>Right-click the planet, <b>Edit PLANET 3</b>. Its settings open: type, width, periapsis and apoapsis (the closest and farthest, in thousands of km), inclination, node, periapsis angle, axis tilt, air, the air's tint, wind, picture, tidal lock, magnetic field and cloud strength.</li></ol>

<img src="images/sm-edit-open.png" alt="The planet's settings window with its fields" width="1008">

The settings window.

<ol start="2"><li>Click a number, clear it, type the new one: width 20000, periapsis 100000, apoapsis 200000, inclination 20.</li></ol>

<img src="images/sm-edit-typed.png" alt="The settings window with the four new numbers typed" width="1008">

The numbers typed.

<ol start="3"><li>Click <b>Ok</b>. The orbit on the picture changes at once.</li></ol>

<img src="images/sm-edit-ok.png" alt="The second planet's orbit is now smaller and leans" width="1008">

The orbit changed.
<ol><li value="1">The status line: <b>Sky Map: PLANET 3: width 12742 to 20000 km; periapsis 239357 to 100000 thousand km; and 2 more; save with Mode &gt; Exit, Yes</b>.</li></ol>

#### The view from the ground, the small screen

<p>For: what the sky looks like from the planet the map stands on.</p>
<ol><li>Click a body on the orbits: the small screen looks at it from where the map stands, and follows it.</li></ol>

<img src="images/sm-ground-click.png" alt="The small screen: a blue sky with a sun, and the words PLANET 3, bearing and height" width="1008">

A click on a planet.
<ol><li value="1">The status line: <b>PLANET 3: the ground view, from where the map stands, looks at it and follows it</b>.</li><li value="2">The small screen's words: the body, its <b>bearing</b> and <b>height</b>.</li></ol>

<ol start="2"><li><kbd>F6</kbd> aims it at the next body above the horizon.</li></ol>

<img src="images/sm-ground-f6.png" alt="The small screen aimed at the next body" width="1008">

<kbd>F6</kbd>.
<ol><li value="1">The status line: <b>The ground inset: aimed at the next body above the horizon, and following it</b>.</li></ol>

<ol start="3"><li><kbd>Shift</kbd>+<kbd>F6</kbd> hides the small screen, and shows it again.</li></ol>

<img src="images/sm-ground-hidden.png" alt="Sky Map with no small screen" width="1008">

The small screen hidden.
<ol><li value="1">The status line: <b>The ground inset: hidden (Shift+F6 shows it again)</b>; the next press says <b>The ground inset: shown</b>.</li></ol>

#### A moon

<p>For: a moon goes round a planet. Pick the planet first.</p>
<ol><li>Right-click the planet, <b>Add a moon</b>.</li></ol>

<img src="images/sm-moon.png" alt="A small moon orbit round the second planet" width="1008">

The moon.
<ol><li value="1">The status line: <b>Sky Map: MOON 4 added round PLANET 3, 384 thousand km out; save with Mode &gt; Exit, Yes</b>.</li><li value="2">With no planet picked, <b>Add a moon</b> says <b>Sky Map: a moon goes round a planet: select a planet first (click it)</b>.</li></ol>

#### Saving, and what the level then holds

<p>For: the star system is kept in the level when you leave Sky Map. Nothing is written before.</p>
<ol><li><b>Mode &gt; Exit</b>. A level with changes asks.</li></ol>

<img src="images/sm-save-ask.png" alt="The window Save changes? with Yes, No and Cancel" width="1008">

Save changes?
<ol><li value="1">The window's words: <b>The level has changes not saved. Yes saves them now. No leaves Sky Map without saving: the changes stay in the editor, and closing it asks again. Cancel stays in Sky Map.</b></li></ol>

<ol start="2"><li>Click <b>Yes</b>. The status line says <b>Saved a copy: Stranded-edited.rif; Camera position saved</b>, and the editor is back on the hub. Open Sky Map again: the same planets and the moon are there.</li></ol>

<img src="images/sm-reopened.png" alt="Sky Map opened again: the two planets and the moon as they were left" width="1008">

Sky Map again, after the save.
<ol><li value="1">The level now holds the star system in its AvPx data (the star system record, <code>AVPXSYST</code>): its stars, planets and moons with their orbits, the home and where on it the map stands, and the clock's start. This run shows that it was written (the same system on the next open); the record's name is from the editor's code.</li><li value="2">From the user guide, not tried here: Steam's AvP and an older AvPx play such a level with its own sky.</li></ol>

#### The level's own sun: Sky > Sun, air and day (AvPx)...

<p>For: the level's own sun, its air and its day.</p>
<ol><li>The bar's <b>Sky</b> menu: <b>Sun, air and day (AvPx)...</b>.</li></ol>

<img src="images/sm-sky-menu.png" alt="The Sky menu with Sun, air and day lit" width="800">

The Sky menu.

<ol start="2"><li>The window has three tabs, <b>STAR</b>, <b>AIR</b> and <b>DAY</b>. On <b>STAR</b> the star's kind is a drop-down: <b>NO SUN</b>, <b>O, THE HOTTEST, BLUE</b> down to <b>A WHITE DWARF</b>, <b>PULSAR</b> and <b>BLACK HOLE</b>, and more below.</li></ol>

<img src="images/sm-sun-dropdown.png" alt="The Sun, air and day window with the star list open" width="1008">

The star list.

<ol start="3"><li>Pick one (here <b>A, WHITE</b>). Its choices appear: the strength of its light, the share of its light left, and whether the sun's label shows on the screen. A preset at the top fills every choice from a look known to be good.</li></ol>

<img src="images/sm-sun-star.png" alt="The STAR tab with A, WHITE chosen and its rows shown" width="1008">

The STAR tab.

<ol start="4"><li><b>AIR</b>: the air or lattice, its thickness, a white overcast, and the banks of cloud. <b>DAY</b>: how the sun moves, the orbit, the seconds a day lasts, the hour it starts at and the latitude.</li></ol>

<img src="images/sm-sun-air.png" alt="The AIR tab" width="1008">

The AIR tab.

<img src="images/sm-sun-day.png" alt="The DAY tab" width="1008">

The DAY tab.

<ol start="5"><li>Click <b>OK</b>.</li></ol>

<img src="images/sm-sun-ok.png" alt="Sky Map after OK, the status line saying the sun was written" width="1008">

After <b>OK</b>.
<ol><li value="1">The status line: <b>Sun, air and day (AvPx): the sun written: A, WHITE</b>.</li><li value="2">With <b>NO SUN</b> picked, the AIR and DAY tabs are empty: their rows show only once a sun is picked.</li></ol>

#### Seeing the level itself: W, and the three Lighting looks

<p>For: how the level looks under the system's sun. <kbd>W</kbd> swaps the orbits for the level, and back.</p>
<ol><li><b>Sky &gt; Lighting: as before (level unlit)</b>, then <kbd>W</kbd>: the level, unlit.</li></ol>

<img src="images/sm-level-unlit.png" alt="Stranded seen from above, with its pictures but no lighting" width="1008">

Unlit.
<ol><li value="1">The words top left: <b>THE LEVEL, unlit. W: back to the orbits.</b></li></ol>

<ol start="2"><li><b>Sky &gt; Lighting: AvPx, all lit</b>, then <kbd>W</kbd>: the level as the game lights it.</li></ol>

<img src="images/sm-level-alllit.png" alt="Stranded, dark, lit by its own lights" width="1008">

All lit.
<ol><li value="1">The words top left: <b>THE LEVEL, as the game lights it.  W: back to the orbits.</b></li></ol>

<ol start="3"><li><b>Sky &gt; Lighting: AvPx, marks unlit</b>, then <kbd>W</kbd>.</li></ol>

<img src="images/sm-level-marksunlit.png" alt="Stranded under the marks unlit look: the same picture as all lit on this level" width="1008">

Marks unlit.
<ol><li value="1">On Stranded this picture and the one before it are the same (0.00% of the pixels differ): the level has no marked blocks to draw differently. The status words say what each row does: <b>Lighting: AvPx, all lit: lit as AvPx lights it, its sun and shadows too, the marks over the lit blocks</b>; <b>Lighting: AvPx, marks unlit: lit as AvPx lights it, every marked block drawn as before</b>.</li></ol>

#### The home, and the clock

<p>For: where the map stands, and the time the system starts at.</p>
<ol><li>Pick a planet, <b>Sky &gt; Set home here</b>: the map moves to it.</li></ol>

<img src="images/sm-sethome.png" alt="The second planet is now the home; the small screen is black, aimed at nothing" width="1008">

Home moved.
<ol><li value="1">The status line: <b>Sky Map: home set: PLANET 3, latitude 0, longitude 0 (it was PLANET 2, 0, 0); save with Mode &gt; Exit, Yes; the ground view looks from there, at its sun</b>.</li><li value="2">The small screen reads <b>aimed at nothing yet</b>: at hour 0.0 the sun is under that planet's horizon, so there is nothing to look at.</li></ol>

<ol start="2"><li><b>Sky &gt; Where on home...</b> asks the latitude (-90 south pole to 90 north pole) and the longitude (0 to 359.99).</li></ol>


<img src="images/sm-where-ok.png" alt="The home with its ring tilted after latitude 45" width="1008">

Latitude 45.
<ol><li value="1">The status line: <b>Sky Map: home set: PLANET 3, latitude 45, longitude 0 (it was PLANET 3, 0, 0); save with Mode &gt; Exit, Yes</b>.</li></ol>

<ol start="3"><li><b>Sky &gt; Pace of the system...</b> asks how many times real time the system runs.</li></ol>

<ol><li value="1">After 60 and <b>Ok</b>: <b>Sky Map: the system's pace is 60 times real time (it was real time, 1 second a second); save with Mode &gt; Exit, Yes</b>.</li></ol>

<ol start="4"><li><kbd>P</kbd> plays the clock forward, again for faster; <kbd>O</kbd> stops a clock that plays forward; <kbd>Home</kbd> goes back to the start. <b>Sky &gt; Start the level's clock here</b> makes the hour on show the level's start: <b>Sky Map: the level's clock starts at system hour 0.00 (it started at 0.00); Home goes there; save with Mode &gt; Exit, Yes</b>.</li></ol>

<img src="images/sm-clock-play.png" alt="The clock playing: the words top left say playing forward" width="1008">

<kbd>P</kbd>.
<ol><li value="1">The words top left: <b>System hour 0.00, playing forward at 1 second a second (real time).</b> The status line: <b>Sky Map: P: playing forward at 1 second a second (real time) (P again faster, O stops)</b>.</li></ol>

#### Two stars, taking a body away, and taking a change back

<p>For: a binary, removing, and undo.</p>
<ol><li>Right-click the star, <b>Add a star</b>: a second star, and the two go round the middle together.</li></ol>

<img src="images/sm-binary.png" alt="Two stars close together in the middle; the small screen shows two suns" width="1008">

A binary.
<ol><li value="1">The status line: <b>Sky Map: STAR 3 added: STAR 1 and STAR 3 are a binary, 13914 thousand km apart, round the middle, their orbits leaned 45 degrees; save with Mode &gt; Exit, Yes</b>.</li><li value="2">A third star is refused: <b>Sky Map: a system holds one star or a binary pair, no more</b>.</li></ol>

<ol start="2"><li>Right-click a planet that has a moon, <b>Remove PLANET 3</b>: its moons go with it, and it asks first.</li></ol>

<img src="images/sm-remove-ask.png" alt="The question: Remove PLANET 3? Its moons go with it: MOON 4. Yes, No" width="1008">

The question.
<ol><li value="1">After <b>Yes</b>: <b>Sky Map: PLANET 3 and its 1 moon removed, PLANET 2 selected; save with Mode &gt; Exit, Yes</b>.</li><li value="2">The home cannot be removed: <b>Sky Map: the map stands on PLANET 3: set home on another planet or moon first (Sky &gt; Set home here)</b>.</li></ol>

<img src="images/sm-remove-home.png" alt="The pop-up on the home planet with Remove dim" width="800">

The home's pop-up.

<ol start="3"><li><kbd>Ctrl</kbd>+<kbd>Z</kbd> takes the last change back.</li></ol>

<img src="images/sm-ctrlz.png" alt="The moon is gone again after Ctrl+Z" width="1008">

<kbd>Ctrl</kbd>+<kbd>Z</kbd>.
<ol><li value="1">The status line: <b>Sky Map: the last change taken back; save with Mode &gt; Exit, Yes</b>.</li></ol>

#### Moving the home planet, and where the map stands on it

<p>For: the home planet has three things to drag, so a mapmaker can move its place or its tilt without leaving the planet. Zoom out with <kbd>Z</kbd> until the planet is small, in with <kbd>A</kbd>.</p>
<ol><li>The home planet, with the map standing on it.</li></ol>

<img src="images/sm-home-before.png" alt="The home planet's ball with its rings and grips, before any drag" width="1008">

The home planet.

<ol start="2"><li>Drag the planet itself (its small square): it goes along its orbit, as any planet does.</li></ol>

<img src="images/sm-home-orbit.png" alt="The home planet at another place on its orbit; the small screen's sun is lower" width="1008">

Along the orbit.
<ol><li value="1">The status line: <b>Sky Map: body dragged: mean anomaly 110.2</b>.</li></ol>

<ol start="3"><li>Drag the pink ring below the ball: the map's place on the planet moves north and south.</li></ol>

<img src="images/sm-home-ring.png" alt="The ring dragged; the small screen shows the sun lower with another bearing" width="1008">

The place on the planet.
<ol><li value="1">The status line: <b>Sky Map: meridian dragged: latitude only: latitude 60.91, longitude 0, local time 16:33</b>.</li></ol>

<ol start="4"><li>Drag the grip above the ball: the planet's axis tilts.</li></ol>

<img src="images/sm-home-axis.png" alt="The axis tilted; the small screen shows a sunset sky" width="1008">

The axis.
<ol><li value="1">The status line: <b>Sky Map: axis dragged: axis tilt 5.97</b>.</li></ol>

#### The rest of the rows, by their status words

<p>The run took every other row of the Sky menu and of the pop-up. Their pictures show little beyond what is above, so for these the editor's own words are given: the status line each row leaves.</p>

<details><summary><span>Every other row and what it said (21)</span></summary><table><tr><th>Row</th><th>The status line it left</th></tr><tr><td>Sky &gt; Show the orbits</td><td>Sky Map: the orbits (W: the level)</td></tr><tr><td>Sky &gt; Set home here</td><td>Sky Map: home set: PLANET 3, latitude 0, longitude 0 (it was PLANET 2, 0, 0); save with Mode &gt; Exit, Yes; the ground view looks from there, at its sun</td></tr><tr><td>Sky &gt; Where on home... (Ok at latitude 45)</td><td>Sky Map: home set: PLANET 3, latitude 45, longitude 0 (it was PLANET 3, 0, 0); save with Mode &gt; Exit, Yes</td></tr><tr><td>Sky &gt; Start the level's clock here</td><td>Sky Map: the level's clock starts at system hour 0.00 (it started at 0.00); Home goes there; save with Mode &gt; Exit, Yes</td></tr><tr><td>Sky &gt; Pace of the system... (Ok at 60)</td><td>Sky Map: the system's pace is 60 times real time (it was real time, 1 second a second); save with Mode &gt; Exit, Yes</td></tr><tr><td>Sky &gt; Lighting: as before (level unlit)</td><td>Lighting: as before (unlit), Strategy Data &gt; Normal is drawn as before; the ground view stays lit</td></tr><tr><td>Sky &gt; Lighting: AvPx, all lit</td><td>Lighting: AvPx, all lit: lit as AvPx lights it, its sun and shadows too, the marks over the lit blocks</td></tr><tr><td>Sky &gt; Lighting: AvPx, marks unlit</td><td>Lighting: AvPx, marks unlit: lit as AvPx lights it, every marked block drawn as before</td></tr><tr><td>Pop-up &gt; Remove, the home planet</td><td>Sky Map: the map stands on PLANET 3: set home on another planet or moon first (Sky &gt; Set home here)</td></tr><tr><td>Pop-up &gt; Add a moon, with a planet picked</td><td>Sky Map: MOON 4 added round PLANET 3, 384 thousand km out; save with Mode &gt; Exit, Yes</td></tr><tr><td>Ctrl+Z</td><td>Sky Map: the last change taken back; save with Mode &gt; Exit, Yes</td></tr><tr><td>Pop-up &gt; Remove, a planet with a moon: Yes</td><td>Sky Map: PLANET 3 and its 1 moon removed, PLANET 2 selected; save with Mode &gt; Exit, Yes</td></tr><tr><td>Pop-up &gt; Add a star</td><td>Sky Map: STAR 3 added: STAR 1 and STAR 3 are a binary, 13914 thousand km apart, round the middle, their orbits leaned 45 degrees; save with Mode &gt; Exit, Yes</td></tr><tr><td>Pop-up &gt; Set home, on a star</td><td>Sky Map: the home isn't set: the game would refuse it: the map stands on a star</td></tr><tr><td>Pop-up &gt; Add a shape..., on a star (the shape folders held no shape file)</td><td>Sky Map: no shape file in the shape folders (the game's shape_rifs)</td></tr><tr><td>Pop-up &gt; Edit a ship..., none in the level</td><td>Sky Map: no ship in this level's sky yet: select a body, then Add a shape</td></tr><tr><td>P</td><td>Sky Map: P: playing forward at 1 second a second (real time) (P again faster, O stops)</td></tr><tr><td>P again</td><td>Sky Map: P again: playing forward at 1 minute a second (P again faster, O stops)</td></tr><tr><td>O</td><td>Sky Map: stopped, after 0.1 system hours (P plays, O plays back)</td></tr><tr><td>Home</td><td>Sky Map: the clock is back at the system's start, held (P plays it)</td></tr><tr><td>Pop-up &gt; Remove, a star</td><td>Sky Map: STAR 3 removed, PLANET 2 selected; save with Mode &gt; Exit, Yes</td></tr></table></details>

## Differences from inteng

It's the same, but works, and you can move the camera with the mouse.

Everything the editor does differently from classic inteng: [Differences from inteng](Differences-from-inteng).

[Back to the contents](#contents)
