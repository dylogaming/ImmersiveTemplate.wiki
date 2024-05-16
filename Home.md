# 📦 The Immersive Template 📦

<details>
  <summary>Change Log</summary>

V 2.2.2 - Fixed first box had hands backwards because wrong hold animation was set-Re-added foot IK (it was removed accidentally in prior update)

V 2.2.1 - Added strafing-Set default anim speed for pickup / put down to 1 for cup & food -Fixed chair 2 not sitting unless interact button pressed multiple times (added delay to end of sit logic)

V 2.2.0 – Focus is on polishing existing features-Added change log to track updates moving forward-Added structsfor each major object element-Removed Player Controller(it was unused)-Removed control rig female-Removed animation blueprint linked layer (not using it, made things more complicated/confusing than necessary)-Removed ‘mass’ variable from Objects (it didn’t do anything)-Fixed camera jitter from chairsby removing a delay node-Fixed “disable movement during” bools –macro only took in one bool-Fixed non-dynamic animation setting-Fixed rate for pickup/put down –put down & release were using pickup rate-Fixed hand colliding with body during interactions –IK gets disabled if arms are angled at crossing point-Fixed IK for 2 handed objects –now hands will dynamically adjust to the correct IK locations according to the object’s scale-Fixed location trace hit –It was calculating height based on sphere collision hit point, not location root-Fixed door replication–It wasn’t replicating before-Fixed location not showing interact text to place down after picking up an object when in range-Modified “Debug” for objects –setting to false will simply hide things like collisions, and other elements in-game, not in editor-Organized functions, macros, variables into groups alphabetically-Set up animation blueprintso it’s ready to integrate-Set “Ignore Offset Reset” variable to false and removed from being instance editable (seems useless for now & takes up space)
</details>


<details>
  <summary>Integration</summary>
# Integration
  

1.	Add $\color{royalblue}{\textsf{Immersive Component}}$ & $\color{royalblue}{\textsf{DYLO Movement Component}}$ to your character 

![image](https://github.com/dylogaming/ImmersiveTemplate/assets/109330535/280b69c4-bda9-424d-bf61-319a3753fe78)



2.	Copy Not Using Immersion macro

![image](https://github.com/dylogaming/ImmersiveTemplate/assets/109330535/0914c488-4225-4dd9-860c-90e3cc7c79e2)

3.	Copy nodes & plug jump logic

![image](https://github.com/dylogaming/ImmersiveTemplate/assets/109330535/b880a992-eadf-4751-972a-f464d3d168ae)

4.	Copy/paste sockets onto your skeleton

![image](https://github.com/dylogaming/ImmersiveTemplate/assets/109330535/b9c1037e-af9c-4631-97a6-b0862fe7b8b9)

5.	Delete the skeleton, replace with yours, hit “Ok” and save, yes it’s okay, everything is fine

![image](https://github.com/dylogaming/ImmersiveTemplate/assets/109330535/e3055ab2-f13c-40be-975b-a66c8afe31cf)





6.	Replace default Anim BP with the ABP_Immersive

Adjust the transforms as needed if player clips through ground

![image](https://github.com/dylogaming/ImmersiveTemplate/assets/109330535/a7c77b8a-6ee7-467f-be01-9a4fe36452e4)
</details>

