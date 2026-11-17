# Start here

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe), build fdd56224. Behaviour is traced from inteng's own code.

<p>AVP_OpenInteng is a level editor for <b>Aliens versus Predator</b> (2000). It does what Rebellion's own editor, <i>inteng</i>,
did: link the level's modules, place objects and enemies, give them their behaviour, light the level, lay out the AI's paths and
waypoints, animate the models. Every screen, menu, key, colour and word was traced from inteng's own code, so it behaves as inteng did.
Where inteng had a bug, ours does what inteng meant to do, and says so (see <a href="Differences-from-inteng">Differences from inteng</a>).
Geometry and textures are made in Blender with the BlendRIF plugin; everything else is done here.</p>
<div><b>Status: alpha.</b> New builds arrive often. Each screen below says what works; each menu's table lists every
item with its state in this build. Module Linking, AutoLink and Strategy are the most complete; Texture Map the least.</div>

### What you need

<ul><li>Aliens versus Predator Classic installed. The editor reads the game's own data: shapes, textures, sounds.</li>
<li>The editor in the game's <code>Tools</code> folder, beside inteng: <code>AVP_OpenInteng.exe</code>, its DLLs, <code>AVP_OpenInteng.ini</code>.</li>
<li>inteng's own files in that folder: <code>inteng.exe</code>, <code>font16.fnt</code>, <code>font8.fnt</code>. The editor reads inteng's
icons, shape names, light marker and fonts from them when it starts; none of inteng is copied into the editor. Without them it still
works, with plain boxes and markers, and says so.</li></ul>

### Opening a level

<ul><li>Double-click a <code>.rif</code>, drag it onto <code>AVP_OpenInteng.exe</code>, or right-click it, <b>Open with</b>, and pick the
editor (tick "Always" once). Any level opens, from <code>avp_rifs</code>, <code>avp_huds</code> or your own folders.</li>
<li>Started with no file it says <i>"Please load a rif file by double clicking on it"</i> and quits, as inteng did.</li>
<li>It opens at the size in inteng's <code>IntengOptions.ini</code> (Screen Width / Height), kept within your monitor: a borderless window
over the whole screen when it fills it, otherwise a normal window. <code>-r1280x720</code> and <code>-w</code> work as inteng's did
(<code>-w</code>: always a normal window). The editor only reads that file; inteng keeps it.</li></ul>

### Saving

<ul><li><b>Save</b> writes the level <b>you opened</b>, at its own place (for example <code>avp_rifs\Genshd1.rif</code>), so the game and
inteng see your changes at once.</li>
<li>The level <b>as you opened it this sitting</b> is kept beside it as <code>Genshd1.rif.bak</code>: however many saves you make, the
<code>.bak</code> is the level from before you started.</li>
<li>It writes safely: first to a temporary file in the same folder, which the game's own loader reads back, and only then is it swapped in.
If anything fails, your file is untouched and the message says which file and why.</li>
<li><b>Like inteng, it also saves by itself</b>, without asking: leaving Module Linking after changing links, Set Current, the end of
AutoLink / Delete Links / Load from file / Add Reverse Links, leaving any mode, and leaving or quitting the hub after a change.
Closing the window writes nothing. <span>next build</span></li>
<li>Save is in each screen's first menu (Mode or File), and on the hub's <b>File, Save</b> (our addition: inteng's hub has none).</li></ul>

### Safety

<p>Every file the editor reads is treated as hostile: a level, a shape file, a link file (.mlf), inteng's own exe and its ini. Each is
size-checked and parsed strictly, and refused with a reason if anything is wrong. A refused edit changes nothing. The editor never
runs anything from a level, never uses a name from inside a level as a path, and never connects to the network.</p>
