# The screen

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe), build fdd56224. Behaviour is traced from inteng's own code.

<img src="images/hub.png" alt="Construction, the hub: a selected object in orange, inteng's own lines top left" width="1008">

The hub on a level: inteng's lines top left, a selected object orange, the bar hidden.
<ol><li value="1">inteng's lines: Frame Rate, Speed and View Distance. The menu bar is hidden until the pointer touches the top edge or Ctrl is held.</li><li value="2">The selected object, drawn orange as inteng draws a selection on the hub.</li><li value="3">Only what lies within the view distance is drawn (H / N change it).</li></ol>

<p>The editor looks like inteng: a black view, inteng's white lines of text top left, and inteng's menus. Everything is drawn in
<b>inteng's own font</b> (<code>font16.fnt</code>), crisp, one pixel per dot.</p>

### The menu bar

<ul><li>Hidden until the pointer touches the <b>top edge</b> of the screen, or <kbd>Ctrl</kbd> is held; it stays while the pointer is on it.</li>
<li>Blue, with white words; the item under the pointer is <b>orange</b>; an item that is "on" is <b>yellow</b>; the access letter is underlined.
A row with a triangle opens a <b>sub-menu</b> (for example <b>Mode, Strategy Data</b>: Normal / No Textures).</li>
<li>Click a title to open it. Once one is open, moving onto another title opens that one.</li>
<li>Menus and dialogs are drawn over everything; while a menu is up, inteng's lines aren't drawn.</li>
<li>Screens inteng built in code (Strategy, Path, Waypoint, Hierarchy, Texture Map, Track Editing) have <b>two bars</b>, as inteng had;
a row too long for the window wraps onto another row. A <b>right click</b> in the view opens the screen's own pop-up menu at the pointer.</li></ul>

### Dialogs and messages

<p>inteng's own windows: black, white frame, red title band, blue buttons. Its questions, lists, number boxes and message boxes appear
where inteng showed them, with its words. <kbd>Return</kbd> and <kbd>Esc</kbd> behave as in inteng.</p>

### Help

<p>Each screen's <b>Help</b> shows inteng's own help pages, laid out as inteng did; click to go on. Nothing else is drawn over them.</p>

### What's ours

<p>Two small things inteng didn't have: the line at the <b>bottom left</b> saying what the last command did, and the <b>field panel</b> (top
right) showing the fields of whatever is selected.</p>
