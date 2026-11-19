What the editor does differently from classic inteng, release by release. alpha.0:

### Inteng "bugs" fixed

**Camera and view**

- Move Rel to Axes (X): Down moves a flown object one step, the same as Up; inteng's Down went about 1000 times as far.
- View distance: holding the key stops at the top value; inteng's number wrapped round and every module vanished.
- Hierarchy Alien and Marine views: they match the game's lens at any window size; inteng's were only right on a 640-wide screen.

**Placing objects and strategy**

- Number boxes: text that isn't a number keeps the old value in Move relative, Move rel. to poly, reverb, Bad Guy and particle boxes; inteng stored garbage.
- Negative Bad Guy values: a negative Active Time, Module Range or Sentry ammo counts as 0; inteng wrapped -5 seconds round to 1275.
- Generator Settings: pressing OK keeps 'Use global generator times' and 'Use own max npc setting' as you set them; inteng swapped them every time.
- Generator rates, particle frequency and speed: rounded, so 0.29 stays 0.29 and 2.3 seconds stays 2.3; inteng cut the end off.
- Armour objects: Edit object properties shows the current Armour type, and you choose 'Enter type' from the list; inteng looked in the Medikit list.
- Saving in Object Placement: placed objects with no strategy keep their game-mode and difficulty settings; inteng's save reset them.
- Copy Strategy from a Linked Switch: makes a Linked Switch with its links emptied; inteng turned it into a Binary Switch.
- Escape on a Mission, Track or Message page: closes only that page; inteng also closed the Edit view under it.
- Mission Objective Description: shown for the right numbers; inteng checked it against the Completed number's limit.
- Multi Switch targets: S or a click on the 'Targets :' line leaves the targets alone; inteng flipped the first target.
- Switch and Mission E pages: a click redraws the tick or box cleanly; inteng left the old one drawn under the new one.
- Track point pages: when leaving the page drops an effect with no targets, the right effect goes; inteng could drop the next one.
- Self Destruct: 'Time until destruction' stops at 32767 seconds, the most the game can count; inteng let you go past it.
- Broken strategy data: a lift with no shape, targets no object has and short lists are left alone; inteng read past them.

**Textures and shapes**

- Turn object 90 degrees (R in Construction): the shape's extents turn correctly and morphing shapes are refused; inteng got x the wrong way round.
- Recentre Shape (Texture Map): a four-corner polygon's true centre goes to the origin; inteng's came out a third too far.
- Updating outside shapes: shapes keep their name and files with doubled chunks are refused; inteng stripped the name, so the game refused the shape, and doubled chunks stopped the editor.
- Shift+G (Texture Map): really goes back to the previous polygon found, wrapping from the first to the last; inteng's didn't go back properly.
- Shift+R (Reset Source Rect): counts Add 1, so the area is full size; inteng's came out one texel short.
- Maintain number of repeats: switching to a picture of a different size keeps the repeats; inteng's changed them.
- Shift+K colour grid: bright colours show as they are; inteng's 24-bit grid drew them dark.
- Multiple Node mode: merged pairs always link as quads, a failed line-up changes nothing, and dragging moves only the nodes you took; inteng's didn't.
- Splitting a textured-and-plain merged pair: picture numbers stay picture numbers and colours stay colours; inteng could turn one into the other.

**Lights, sound and paths**

- Cancel on a new sound (Track Editing, a placed hierarchy's Sounds > Add, a generator's Sound): adds nothing; inteng left a 'Not Set' sound behind.
- Shift+T (Update Track Positions) while editing a track: writes that track and ends Track Editing; inteng stayed in Track Editing with no track.
- Lamp Spread (Light Sourcing): shows and edits each lamp's own Spread; inteng showed the headlight's 87.89 degrees for every lamp. The game ignores this value.
- Copied lamps (C, then V): the copy loads in the game, with the original's game-mode, platform and difficulty settings; inteng's pasted lamp didn't load.
- Changed lights: the marker still spins, but the light is saved facing its real direction; inteng saved it turned by however long the screen was open.
- Waypoint lines: a waypoint's lines to its modules start from where its aim point is now; inteng left them at the old spot.
- Waypoints on unevenly scaled levels: saving leaves untouched waypoints exactly as the file holds them; inteng nudged them.

**Files and safety**

- Collections text file (Hierarchy): named after the model, for example hnpcmarine.txt; inteng always named it '.txt'.
- Write C File: we fix six inteng output bugs, among them wrong animation frames, a crash when there is no picture list, and unescaped picture names.
- IntengOptions.ini: read only, never written back, and a broken or oversized one can't overrun the editor; inteng wrote it back and read it unsafely.

**Screens, menus and keys**

- Shape Chooser: opening it unselects the current object, fully stops a flight and closes split screen; inteng left them half-done.
- Hierarchy deltas: with Y on, holding , or . moves a stopped delta's time along with the main sequence but leaves it stopped; inteng set it playing.
- AutoLink door links: modules seen through a door go under that door, even when another branch is open first; inteng could put them under the wrong link.
- AutoLink > Load from file: the record counter counts up and your camera stays where it is; inteng always showed 000 and moved the camera to each saved view.
- AutoLink pictures: drawn and read in 32-bit colour by our own renderer, so it works on modern desktops and leans toward more links; inteng's was made for 16-bit displays.
- Adjacent Modules, Yes to 'adjacent modules don't touch ... delete?': deletes only that pair; inteng also deleted every later entry in the list.
- Adjacent Modules, Delete on a module not in the list: changes nothing; inteng still lowered the count and broke the list.

### What's different from classic inteng

- Move camera with the mouse! Right-drag to look around or to turn the object you're flying, and a plain right click still opens the pop-up; inteng had no mouse look.

**Camera and view**

- Collisions (L): a flown object stops at walls by the game's own collision code and its collision shape; inteng used its own ellipsoid.
- Insert zoom: stops at 10 times closer; inteng's let you zoom in much further.
- Split view: the three views and the 3D view split the window into quarters at any window size; inteng's quarters were fixed at 320 x 240.
- Highlights: Show All, Show Polygon Counts, Module Overlaps and the Texture Map selection (yellow) are tints over the textures; inteng repainted them plain or drew an outline.
- Gouraud lines: with Gouraud on, the white lines of Polyline and textured Filled polyline take the level's light; inteng's were always hard white.
- Filled Polyline (9) with textures off: black faces with white edges, a hidden-line view you can't see through, unlike inteng's.

**Placing objects and strategy**

- Special object names: Object Placement shows each one's short name beside its icon, hidden by walls and by T just like the icons; inteng showed only icons.
- Strategy Edit views: open in a centred, framed box (640 x 480 or more) over the level; inteng blacked out the screen.
- Snap To Vertex: placed objects follow the pointer live, as in inteng; special objects still snap with one click.
- Flying a placed hierarchy (F): it only moves (the turn keys don't turn it) and stopping writes its new place, unlike inteng.
- Placed hierarchy windows: Edit and 'Edit sound times' close while you pick from a list, then open again, unlike inteng's.
- Delete Module's Data: needs exactly one selected object and says what it removed; inteng said nothing.
- P on a placed shape with no outside file: copies the whole object (strategy, notes, track and all), turned to face the view, unlike inteng.
- Strategy Data flag page: M selects at most 256 modules, and the status line says so when there are more, unlike inteng.

**Textures and shapes**

- Shape folder: outside shapes, and quick-create's missing shapes, come from ShapeFolder= under [Editor] in AVP_OpenInteng.ini, or else shape_rifs beside the editor; inteng used RifSearchPath.
- Outside shapes on open: brought up to date as in inteng, and the status line now names the shape files that were updated.
- Missing pictures on open: the status line and log say how many failed to load; those polygons still show as white lines, as in inteng.
- Rescale, = and -: refuse a size of 0 and shapes other objects share, and show the scale so far; inteng didn't refuse them.
- Fix Tears: refuses shared or morphing shapes, and the status line says why; inteng didn't refuse them.
- Merge Objects: refuses, with a reason, objects others point at (switch targets, doors), modules, and shapes with sequence animation or CONSHAPE data; inteng didn't refuse them.
- Shared shapes in Texture Map: every object sharing the shape shows the change at once; Return still asks, as in inteng, which objects get it.
- Texture Map Find: goes straight to the first polygon found, without inteng's question; when nothing is found it says 'All polygons have been done.'
- Texture Map keys: inteng's keys (C is Select Texture, E and R turn 90 degrees), plus our Page Up/Down, S plus an arrow, and = / - for scale.
- Texture Map Ctrl+Z (texture counts by zone): inteng had it; ours isn't built yet, and the status line says so if you press it.
- Anim > Sequence: Change Properties (Texture Map): a single typed line of six numbers; inteng had a dialog.
- Texture Map AutoSave: lasts only until you close the editor, saves every time the minutes pass, and 0 turns it off, unlike inteng's.

**Lights, sound and paths**

- Sounds: loaded and played by the game's own sound code, so an installed game's fastfile sounds show up in Sound Edit's list and play, unlike inteng.
- Light Sourcing: the view starts with the level's own baked colours ('No PreLight' lights off), only lights you switch change it, and left click picks lights, unlike inteng.
- Light times: above 32767 ms is refused with a message, because the game can't load more; below 0 still becomes 0, as in inteng.
- Waypoint mode: each change goes into the level straight away, and Add / Remove Module say when there is nothing to work on; inteng did nothing.
- Create Path: takes the smallest unused path number, so it never replaces an existing path, and refuses numbers outside 0-255, unlike inteng.
- Play Track: moves the object with the game's own track code, so a 'Use Track Smoothing' track curves as it will in the game, unlike inteng.
- Track Editing: also draws the whole track as grey lines, with start and end crosses and the marker's axes, next to inteng's two objects.

**Files and safety**

- Safe save: the game's own loader checks a temporary copy first; if anything fails, your level is untouched and the status line says why. inteng had no such check.
- Backup: the first save in a sitting keeps the level as you opened it as `<level>.rif.bak`, and later saves leave it alone; inteng kept no backup.
- Refused edits: an edit the game couldn't load (for example a path number outside 0 to 255) changes nothing and the status line says why; inteng had no such check.
- Open with: any .rif is checked (at most 16 MB, a valid name) and opened from the editor's own copy, and Save writes back to your file; inteng had no such checks.
- One editor per folder: a second one says another is running and stops before it touches any file; inteng had no such guard.
- AutoLink > Load from file: checks the whole .mlf first and refuses a broken one, giving the reason and record number, with the level untouched; inteng had no such check.
- Output folder: Write Asc File, Write C File, the collections text and screenshots go to Documents\AVP_OpenInteng, never into the game folder like inteng's files.
- Camera slots F1 to F10: kept per level in the editor's own camera folder, and a damaged slots file is ignored, unlike inteng.
- Icons, light markers and font: inteng's own, read from your inteng.exe and Tools\font16.fnt; if one is missing or a different version, plain stand-ins show and the status line says why.

**Screens, menus and keys**

- Start window: a framed 1280 x 720 window, set by StartWidth=, StartHeight= and Windowed= in AVP_OpenInteng.ini; a classic IntengOptions.ini size still wins.
- Full screen: we never take over the display, with no exclusive full screen and no resolution change, unlike inteng; a monitor-sized window simply covers the screen.
- Hub File menu: has Save, right after Quit, which saves the same way as Object Placement's Save; inteng's hub had none.
- Status line: most screens say at the bottom what a command did or why it was refused, for example Texture Map Undo/Redo counts; inteng had no such line.
- Field panel: on every screen except the hub, selecting something can open a panel on the left that lists its fields; inteng had no such panel.
- List choosers (Select Object, Select shape and others): arrows, Page Up/Down and Home/End move a red highlight, and Enter picks; inteng's didn't work from the keyboard.
- Text boxes: the one you're typing in shows a _ cursor after its text; inteng's showed none.
- Hierarchy: Home and End go to the previous and next sequence; inteng had no such keys.
- Screenshots: Print Screen or Shift+F12 saves a PNG to Documents\AVP_OpenInteng\shots; inteng had no screenshot key.
- Options: switches are saved in AVP_OpenInteng.ini and Select by polygons starts ticked (inteng's started unticked); Prefer .BMP and Use Polygon View Distance only tick for now.
- AutoLink in the background: the editor keeps drawing and you can keep looking around, and a right click still cancels it; inteng froze until it finished.
- AutoLink tiles: while it runs, the pictures it works from show as 320 x 240 tiles in the view's bottom-right corner; inteng showed only a counter.
- AutoLink keeps old links: it never leaves a module with no links, so if it finds none, even with 'delete old', the old links stay, unlike inteng.

## alpha.2

### What's different from classic inteng

- Gizmo: arrows to move, rings to turn and a centre ball on everything you place, in Object Placement, Light Sourcing, Track Editing, Strategy Data and Waypoint; inteng had no gizmo.
- Gizmo keys: G switches between the world's axes and the object's own, Shift turns in 15-degree steps, Esc while dragging puts it back and Ctrl+Z undoes the last move; none of these are keys of inteng's Object Placement.
- Live dragging: what you drag is drawn moving, in the 3D view and the split screen's three views, and where you let go, with no save needed.
- Slide placement: the centre ball slides an object over the floor or wall under the pointer, meeting each with its side nearest that surface and turned as little as possible; G while sliding stands it on its up side instead. Inteng had no surface placement.
- Waypoint mode, alien list: a click picks the box nearest along your view, a click on the floor makes a 2 x 2 x 2 m waypoint, a drag from box to box links them (Shift aliens only, Ctrl one way), a click on a link cycles its flags, and Delete takes out the picked link or waypoint; inteng did these from its menus.
- Video picker: Strategy's Message view lists the videos in your game's FMVs folder and plays one with its sound; inteng took a typed number only.
- Screen text names a file, never its full path (Sound Edit's title, "Saved a copy:"), so your Windows user name stays out of screenshots; inteng showed the full folder.
