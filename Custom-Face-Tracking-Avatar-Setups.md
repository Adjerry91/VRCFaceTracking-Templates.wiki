# Intro
Face tracking add-ons do not cover custom avatar setups. Usually you will need to transfer clothes, accessories, and materials to the face tracking model. This can be typically done easily with Pumpkin’s Avatar Tools. If the mesh FBX has been modified Pumpkin’s Avatar Tools method does not work.

# Easiest Solution
Keeping avatar modular is very strongly recommended. If the clothes and items to an avatar are just VRCFury prefabs just add them to the face tracking version. 

# Pumpkin Avatar Tools
Pumpkin avatar tools is an Unity plugin tool that can copy one avatar asset to another. Understanding how the face tracking templates work on models is required. See template setup guide.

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
* Add [CATS Plugin](https://github.com/AraHaan/cats-blender-plugin/tree/development) plugin to Blender

### Process
1. Import both models into Blender
2. Line up the meshes. These need to be overlayed. If there are major differences mesh data transfer will not work. 
3. On the Source Mesh uncheck the all the blendshapes besides the face tracking blendshapes. 
![MeshDataTransfer01](https://github.com/user-attachments/assets/27809be6-7baf-4ad2-bc95-4fbf772363a7)
4. On the target mesh go to Mesh Data Transfer. Selection Nearest, Shape Keys, Exclude Muted, and World Space. Click Transfer
![MeshDataTransfer02](https://github.com/user-attachments/assets/44651174-4d1d-428b-8fac-9abe1369fdc7)
5. Mesh will show up now on the target mesh. Verify that they move correctly.

Tip - If mesh is sticking together use CATS feature "Apply to Basis" with blendshape both meshes have that are the same to separate the mouth. Typically this would be AH shape. Remember to revert the shape when completing mesh data transfer.




