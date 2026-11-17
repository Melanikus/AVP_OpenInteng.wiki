# What's new

The newest builds, newest first. The mode pages describe the editor as of the alpha.0 manual; anything listed here is newer than them.

## Testing build c153e52f (2026-11-17)

### Creating lamps
- **Light Sourcing:** select a placed lamp, press **C**, move the camera, press **V**. A new lamp object (`Light0`, `Light1`, ...) is made at the camera, after the Name Object box, with the copied lamp's shape and light.
- **Object Placement:** set an object's Type to **Placed light** (Object > Edit) and leave the mode: inteng's save gives it a default light (white, Omni, on).
- Fixed from inteng: inteng's pasted lamp never appeared in the game (it had no load bits). Ours takes the copied lamp's.
- **O** works with placed lamps. A click takes the lamp under the pointer, or else the nearest light on screen, so placed lamps no longer need Select: Object. **T** (up / down colour) is per lamp. Changed lights' markers spin, as in inteng.
- Note: leaving Object Placement runs inteng's save of every object. On Furyall, `leadlite1` becomes a lamp the first time, as inteng does.

### The view
- Objects you make in a sitting are drawn and can be clicked at once.

### Waypoint, as inteng's
- AI modules are green when they have waypoints, white when not, red when picked.
- Waypoints are wire boxes in the 3D view (the current one red, the base magenta). Links are two-colour lines; the red half is the one-way end.
- **Create Waypoint** starts an empty box: drag it out in the three views (centred on the module, 50 mm a pixel, **>** / **<** zoom, **Shift + right drag** pans). A press takes one face. The box's size shows in mm.

### Hierarchy
- The vertex pick works on the skin's polygons (Shift takes points off), the platform floor shows with Toggle on/off, and the view uses inteng's lens.

### Strategy Data
- Generators and sounds are named in the lists and lines (they showed "?" or nothing).

## Coming next (handed, not yet merged)
- An object's glide, orbit and turn as inteng's, and numpad * to level it.
- The camera's turn time-based as inteng's. **Numpad 8 pitches down and 2 up**, as in inteng (ours was the other way round).
- Module Linking's "Calculating ..." words, and no status line, as inteng's.
- The **=** / **-** keys scale the current placed object.
