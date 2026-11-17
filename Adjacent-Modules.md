# Adjacent Modules

> This page is generated from the same source as the manual that ships with the editor (`manual\MANUAL.html` beside AVP_OpenInteng.exe), build fdd56224. Behaviour is traced from inteng's own code.

<p>The AI's map of the level: for each module, the modules next to it and the <b>entry points</b> where you cross from one to the other.
The game builds its AI module graph from these, so aliens and NPCs find their way room to room when you can't see them.</p>
<ul><li><b>Base, Set Current</b> a module; <b>Link, Add / Delete</b> its neighbours.</li>
<li><b>Recalculate Entry Points</b>: inteng's own computation (it matches the stock levels).</li>
<li><b>Find Not Done</b>: the modules with no neighbours yet. <b>Show All</b>: which modules have a list.</li>
<li>Leaving Module Linking with <b>Exit + New Adjacencies</b> / <b>Exit + All Adjacencies</b> works these out for you.</li></ul>
<details><summary><span>Every menu item and its state</span> <span><b>11</b> work · 1 did nothing in inteng · of 12</span></summary><div><table><thead><tr><th>Menu</th><th>Item</th><th>State</th></tr></thead><tbody><tr><td>Mode</td><td>Exit</td><td><span>Works</span></td></tr><tr><td>Link</td><td>Add</td><td><span>Works</span></td></tr><tr><td>Link</td><td>Delete</td><td><span>Works</span></td></tr><tr><td>Link</td><td>Copy from VModules</td><td><span>Did nothing in inteng either</span></td></tr><tr><td>Base</td><td>Set Current</td><td><span>Works</span></td></tr><tr><td>Base</td><td>Show All</td><td><span>Works</span></td></tr><tr><td>Base</td><td>Find Not Done</td><td><span>Works</span></td></tr><tr><td>View Mode</td><td>Polyline</td><td><span>Works</span></td></tr><tr><td>View Mode</td><td>Filled Polyline</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Select by polygons</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Toggle View Distance</td><td><span>Works</span></td></tr><tr><td>Misc</td><td>Recalculate Entry Points</td><td><span>Works</span></td></tr></tbody></table></div></details>
