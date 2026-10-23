# Intro
Face tracking add-ons do not cover custom avatar setups. Understanding how the face tracking templates work on models is required. See [template setup guide](https://github.com/Adjerry91/VRCFaceTracking-Templates/wiki/Face-Tracking-Template-Setup).

### The Fundamentals of the template that need to be fulfilled
1. Face tracking blend shapes are on the model mesh and named correctly
2. Face tracking prefab (Face Tracking Animations)
3. Modifications of the FX controller to block hand expressions and any auto blink logic

### Methods of Avatar Setup
1. Mesh Override
2. Pumpkin Avatar Tools
3. Mesh Data Transfer

⚠️Before proceeding make sure you are a creating backup of your avatar⚠️

# Mesh Override
This method will work with most models as long the perquisites are fulfilled. This method can be applied to existing avatar setups without the need of redoing the avatar.

### Perquisites
* Face tracking FBX has the same amount of bones and names as base FBX

### Process
1. On your existing model click on the “Body” skinned mesh renderer
2. In the Project window navigate to the “_[Avatar Name]_ - Jerry’s Face Tracking/FBX” folder. 
3. Replace the “Mesh” with the modified FT mesh by dragging the “Body” mesh from modified FT FBX.
![Screenshot 2024-12-23 093323](https://github.com/user-attachments/assets/a4456ce6-bf17-4d58-8997-09985f4061ea)
Tip - Unity by default has project window icons huge which is not very helpful. Use the slider in the bottom right corner to change the view scale.
4. In the Project window navigate to “_[Avatar Name]_ - Jerry’s Face Tracking/Setup'' and grab the corresponding "VF - VRCFT - _[Avatar Name]_" prefab and add it to the model. Note - This has face tracking prefab in the prefab and other extra controls for face tracking
5. On the “Avatar Descriptor” > “Playable Layers” replace FX controller and modified parameter list (Modified for taking advantage of VRCFury parameter compressor) with modified version in “AVATAR - Jerry’s Face Tracking/Setup''. Add VRCFury BlendShape Link to link face tracking to other mesh if needed.
![Screenshot 2024-12-23 093604](https://github.com/user-attachments/assets/db57fc7b-b760-470f-abc1-c912bb7daf97)


# Pumpkin Avatar Tools
Pumpkin avatar tools is an Unity plugin tool that can copy one avatar asset to another.

### Perquisites
* No additional mesh added to the face
* Unity Knowledge
* Add [Pumpkin Avatar Tools](https://github.com/rurre/PumkinsAvatarTools) to Unity

### Process
1. Add the face tracking FBX to the scene
2. Go top of Unity and open Tools > Pumpkin > Avatar Tools
![AvatarTools01](https://github.com/user-attachments/assets/443f497b-7046-4849-b353-a813cb7f1cd2)
3. Go to the Copy Components section of the Avatar Tools
4. Add target avatar FBX in Avatar and source to Copy From
![AvatarTools02](https://github.com/user-attachments/assets/33e80c91-9473-4a13-916d-7fa65e50e486)
5. Verify copy component options. VRCFury is off by default, check the VRCFury components to copy if the avatar includes VRCFury components
6. Click Copy Components button
![AvatarTools03](https://github.com/user-attachments/assets/9c0e5259-a1d1-4272-985c-f0f3983d1b77)

# Mesh Data Transfer
Mesh data transfer is a Blender add-on tool that allows the transfer of blendshapes (Shape Keys) from one mesh to another. There is some setup is required to transfer the blendshapes

### Perquisites
* No additional mesh added to the face
* Blender Knowledge
* Unity Knowledge
* Add [Mesh Data Transfer](https://mmemoli.gumroad.com/l/tOKEh) plugin to Blender
* Add [Shape Keys Extra](https://github.com/p2or/blender-shapekey-extras) script to Blender
* Add [CATS Plugin](https://github.com/AraHaan/cats-blender-plugin/tree/development) plugin to Blender ⚠️**END OF LIFE**⚠️
   - Main branch/Released version: Blender 2.79, 2.8x, and 2.9x
   - Dev Branch: Blender 3.0 to 3.6.x (recommend unofficial for 3.6.x)
   - [Unofficial Cat's](https://github.com/teamneoneko/Cats-Blender-Plugin) Blender Plugin: Blender 3.6.x to 5.0
   - Substitute CATS plugin with [Avatar Toolkit](https://github.com/teamneoneko/Avatar-Toolkit) plugin (Blender 4.5.x+)

_Tip - If there are existing face tracking blendshapes (UE, ARkit, SRanipal) on the avatar it recommend to remove these blendshapes._

### Process
1. Import both models into Blender
2. Line up the meshes. These need to be overlayed. If there are major differences mesh data transfer will not work. 
3. On the Source Mesh uncheck the all the blendshapes besides the face tracking blendshapes. 
![MeshDataTransfer01](https://github.com/user-attachments/assets/27809be6-7baf-4ad2-bc95-4fbf772363a7)
4. On the target mesh go to Mesh Data Transfer. Selection Nearest, Shape Keys, Exclude Muted, and World Space. Click Transfer
![MeshDataTransfer02](https://github.com/user-attachments/assets/44651174-4d1d-428b-8fac-9abe1369fdc7)
5. Mesh will show up now on the target mesh. Verify that they move correctly.

Tip - If mesh is sticking together use CATS feature "Apply to Basis" with blendshape both meshes have that are the same to separate the mouth. Typically this would be AH shape. Remember to revert the shape when completing mesh data transfer.




