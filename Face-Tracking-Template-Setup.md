## Introduction
This setup will go over how to set up the face tracking template animations to drive blend shapes and eye movements to Unity for VRChat.
 
## Prerequisites
* Unity 2022 (Required after v5.2.0+)
* VRChat SDK 3.7.0+ (Required after v6.3.2+ for VRC Constraints used in the face tracking debug panel)
* [VRCFaceTracking](https://docs.vrcft.io/docs/intro/getting-started) v5 setup and working. i.e. Test public face tracking avatars first before doing customs. 
* Avatar with [SRanipal](https://docs.vrcft.io/docs/v4.0/category/intermediate), [ARkit](https://arkit-face-blendshapes.com/), and [UnifiedExpressions](https://docs.vrcft.io/docs/tutorial-avatars/tutorial-avatars-extras/unified-blendshapes) Blend Shapes (Case Sensitive)
 If you don’t know take look at this [Face Tracking Conversion](https://docs.google.com/spreadsheets/d/118jo960co3Mgw8eREFVBsaJ7z0GtKNr52IB4Bz99VTA/edit) for naming
* Avoid unpacking FBX, make sure eye bones are assigned rig configuration before unpacking.
* Face tracking animations are pointed to the ```Body``` skinned mesh render by default. If face tracking shapes are on a different skinned mesh render, you will need to change VRCFury component to rewrite animations clips prefix. For example if face tracking shapes are on ```Face``` mesh you will need to rewrite ```Body``` to ```Face```. Rewrite feature is NOT available on Modular Avatar prefabs. See Additional Setup - [Non-Standard Mesh Names](https://github.com/Adjerry91/VRCFaceTracking-Templates/wiki/Face-Tracking-Template-Setup#additional-setup---non-standard-mesh-names) section 

## Face Tracking Menu Controls
Face tracking template has menu controls to allow toggling of the following:
* EyeTrackingActive (Bool) -  If true enables all eye tracking animations (VRCFaceTracking) and disables VRChat eye tracking 
* LipTrackingActive (Bool) - If true enables all  lip tracking animations (VRCFaceTracking)
* VisemesEnable (Bool) - If true enables Visemes. 
_Tip - Recommend to leave VisemesEnable on with lip tracking as face tracking has network lag and is not useful for talking._
* EyeDilationEnable (Bool) - If true enables dilation tracking
* FacialExpressionsDisabled (Bool) - If true disables facial expressions. This does not do anything within the face tracking template, it is intended to be used in transitions for hand gestures on the FX layer to disable them when either eye or lip tracking is activated.

## Prefab Setup
1. Add/Import [VRCFury](https://vrcfury.com/download) or [Modular Avatar](https://modular-avatar.nadena.dev/)
2. Add/Import VRCFT Jerry's Templates from [Jerry's VRCFT Templates Listing](https://adjerry91.github.io/VRCFaceTracking-Templates/) repository listing URL https://Adjerry91.github.io/VRCFaceTracking-Templates/index.json
3. Go to the **Packages/VRCFT - Jerry’s Templates/Prefabs** folder. You will see the different available blend shape VRCFury and Modular Avatar Face Tracking prefab templates. \
![image](https://github.com/user-attachments/assets/cca8fee8-503f-4e40-8d8f-57bb58b48a2e)\
   _Tip - you can change the view of the project window text on the bottom right slider_\
   _Note - There are two version of Unified Expressions template. Use normal one for TongueOut blend shape and use TongueSteps for TongueOutStep1 and TongueOutStep2 blend shapes._
4. Drag the corresponding template prefab to the base of the avatar. \
![image](https://github.com/user-attachments/assets/e5dcd808-207a-4027-8ed6-97efc7076679)

## Additional Setup - Modify Animators
Blocking hand gestures and blinking overlaying with the face tracking.
1. Show Animator and Animation Windows\
![image10](https://github.com/user-attachments/assets/d5bc0917-3ea8-4748-a078-ddcb3f62ec15)\
2. Create the following parameters:
   * **EyeTrackingActive** (Float)\
_Note - in parameters list EyeTrackingActive is a bool but in the animator it has to be float because of the face tracking template type casting._
   * **FacialExpressionsDisabled** (Bool)\
![image1](https://github.com/user-attachments/assets/4d225ae2-c65e-4fbf-9ef6-4902ccb5e60f)
3. Add conditions for all hand gestures transitions to disable hand emotes. Click plus icon and add **FacialExpressionsDisabled** and set it to **False**. The toggle will automatically turn off gestures when starting face or eye tracking.\
![image3](https://github.com/user-attachments/assets/77b3708f-88bd-4ebc-8397-129f0ed3cd0c)   
4. If blink is within the FX animator, add transition logic to disable the blinking animation. 
   * **EyeTrackingActive Greater 0.5** is equivalent to **True**
   * **EyeTrackingActive Less 0.5** is equivalent to **False**\
![image7](https://github.com/user-attachments/assets/be363ce0-f928-4970-86ee-25351858bede)
![image8](https://github.com/user-attachments/assets/e8589c01-bb11-44e2-b9dc-9187233584e6)
   _Note the multiple arrows on the exit transitions is equivalent to “OR” logic statement. Right click transition from and select make transition then select exit as the destination. Click the exit transition arrows and you will see a new transition added to the list. Expand the settings, uncheck the exit time and change the transition duration desired, this is the time delay for the transition._

## Additional Setup - Non-Standard Mesh Names
This section is only needed when the face tracking blend shapes are NOT on Skinned Mesh Renderer named “**Body**” in the root of the avatar. 
1. Unpack the prefab
2. Under VRCFury Full Controller go to “Advanced Options”
3. Click the “+” to add Path Rewrite Rules
4. Add “Body” to the “If animated path has this prefix” (This is same for all avatars)
5. Add the name of the mesh to the “Then” section”; this can also be a path to the skinned mesh. In this example face tracking shapes are on “Zeedah” skinned mesh renderer. \
![image](https://github.com/user-attachments/assets/cec0b395-4d31-4978-8796-36c887caa869)
6. Debug panel will also need to be remapped to the mesh with the face tracking blendshapes. Change to the new mesh name in the “Name of skinned mesh object on avatar” \
![image](https://github.com/user-attachments/assets/6770fcce-3df3-4b5c-ad92-70542eb6ae5c)


## Testing in Unity
Testing in Unity verifies your model works without needing to go VRChat. It easier to debug problems in Unity than in game.
1. Import [Lyuma Av3Emulator](https://github.com/lyuma/Av3Emulator) (Use version 3.2.6, there is bugs with 3.2.6+ that break face tracking)
2. Click on play mode in Unity
3. Enable **Avatar 3.0 Emulator** \
![image6](https://github.com/user-attachments/assets/1b184560-c356-4b65-8bf0-935200cba237)
4. Click on the avatar to test. You will see a Gesture Manager Av 3 Menu and Lyuma Av 3 Runtime on the avatar.\
![image18](https://github.com/user-attachments/assets/4442db4a-4173-4891-a1d1-6c14f8be0b04)
5. Go in menu an enable eye and lip tracking \
![image9](https://github.com/user-attachments/assets/07dd8feb-407c-4707-9011-10feb57ca4b6)
6. Scroll down the inspect to the “User Input” section and expand floats. \
![image12](https://github.com/user-attachments/assets/ba1c7394-b5dd-4f36-9434-7b74c59e34c2)
7. Test each of the sync float parameters to see to test that they control the avatar. \
![image4](https://github.com/user-attachments/assets/65169c8d-0af4-4ba0-8655-eaba50ec5099)
