# 📦 The Immersive Template 📦

<details>
  <summary>Change Log</summary>

V 2.2.2 - Fixed first box had hands backwards because wrong hold animation was set-Re-added foot IK (it was removed accidentally in prior update)

V 2.2.1 - Added strafing-Set default anim speed for pickup / put down to 1 for cup & food -Fixed chair 2 not sitting unless interact button pressed multiple times (added delay to end of sit logic)

V 2.2 – Focus is on polishing existing features-Added change log to track updates moving forward-Added structsfor each major object element-Removed Player Controller(it was unused)-Removed control rig female-Removed animation blueprint linked layer (not using it, made things more complicated/confusing than necessary)-Removed ‘mass’ variable from Objects (it didn’t do anything)-Fixed camera jitter from chairsby removing a delay node-Fixed “disable movement during” bools –macro only took in one bool-Fixed non-dynamic animation setting-Fixed rate for pickup/put down –put down & release were using pickup rate-Fixed hand colliding with body during interactions –IK gets disabled if arms are angled at crossing point-Fixed IK for 2 handed objects –now hands will dynamically adjust to the correct IK locations according to the object’s scale-Fixed location trace hit –It was calculating height based on sphere collision hit point, not location root-Fixed door replication–It wasn’t replicating before-Fixed location not showing interact text to place down after picking up an object when in range-Modified “Debug” for objects –setting to false will simply hide things like collisions, and other elements in-game, not in editor-Organized functions, macros, variables into groups alphabetically-Set up animation blueprintso it’s ready to integrate-Set “Ignore Offset Reset” variable to false and removed from being instance editable (seems useless for now & takes up space)
</details>

<details>
  <summary>Integration</summary>
  
  Your content goes here.
</details>

