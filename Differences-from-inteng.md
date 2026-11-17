# Differences from inteng

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe), build fdd56224. Behaviour is traced from inteng's own code.

<p>The editor behaves as inteng did. These are the differences, each written down with inteng's code addresses in the team's notes.</p>

### Chosen by the owner

<ul><li><b>Save</b> keeps the level as you opened it as a <code>.bak</code>, and writes through a temporary file the game's loader checks
first; the hub has <b>File, Save</b>.</li>
<li><b>AutoLink</b> reads its pictures in 32-bit (inteng only worked on 16-bit displays), runs without freezing the view, and shows its
pictures in the corner (inteng showed only the counter). Load from file leaves your camera where it is.</li>
<li>The window opens at <code>IntengOptions.ini</code>'s size but never takes the display over (no exclusive full screen).</li></ul>

### inteng's bugs, fixed

<ul><li>The view distance wrapped round past its largest value and hid everything; it now stops there.</li>
<li>Generator Settings swapped "use global times" and "own max", and saved a rate of 0.29 as 0.28.</li>
<li>Enemy and particle windows mangled text that wasn't a number, wrapped negative numbers, and saved 2.3 s as 2.2.</li>
<li>Mission Objective's Description limit read the Completed number; E pages left old marks under new ones, and left Escape pressed so it
closed the view below.</li>
<li>Scrubbing with <kbd>,</kbd> / <kbd>.</kbd> started a stopped delta; the collections file was always named ".txt".</li>
<li>Reading <code>IntengOptions.ini</code> could run past the file and overflow a 200-byte buffer.</li>
<li>Copying a Linked Switch made a Binary Switch. <span>being fixed</span></li>
<li>inteng's hub warned "This file is read only" on every entry; ours never needs to.</li></ul>

### The game's side

<ul><li>Console and Teleport strategies are read by the game but set up nothing: they do nothing in AvP.</li>
<li>The editor reads inteng's icons, fonts and markers from your own inteng.exe; none of inteng is shipped with it.</li></ul>
