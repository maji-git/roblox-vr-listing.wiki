# Adding VR Support to your game

Thank you for considering adding VR support to your game! There's multiple ways to add VR support to your game. Depending on how you want VR users to interact with your game.

## Adding movements to characters

If you simply want VR users to be able to animate their own avatars, you can choose either of these two methods:

1. [Roblox AvatarGestures API](#roblox-avatargestures-api)
2. [Nexus VR Character Model](#nexus-vr-character-model)

### Roblox AvatarGestures API

Roblox AvatarGestures API is the new API from Roblox that allow VR users to animate their avatars. You can simply turn it on with a few toggles.

1. Go to Model Tab

![image](https://github.com/user-attachments/assets/bfccd340-8b5b-4baa-95d1-124325fc4d62)

2. Look for Service option and click it.

![image](https://github.com/user-attachments/assets/c697cd4f-56e0-419f-97b4-95262805fd43)

3. Insert VRService

![image](https://github.com/user-attachments/assets/7e81d8c1-4264-492b-bc7f-d5b64fc60148)

4. In explorer, select VRService

![image](https://github.com/user-attachments/assets/3beeafcc-3662-41e2-9732-53350df80005)

5. And last, in properties tab. Enable AvatarGestures

![image](https://github.com/user-attachments/assets/a1ded8f9-386c-451a-a4b0-883e99ebb4d0)

### Nexus VR Character Model

Nexus VR Character Model is an open-source VR system developed by [TheNexusAvenger](https://www.roblox.com/users/25691148/profile). You can add VR support using Nexus VR by simply adding script into your game.

1. Get [Nexus VR Character Model](https://create.roblox.com/store/asset/1547146240/Nexus-VR-Character-Model)

2. Insert `NexusVRCharacterModelLoader` script in `ServerScriptService`

![image](https://github.com/user-attachments/assets/bed58fe5-096d-4e3c-b26e-146c39e0f395)

3. That's it! You can also configure it's behavior in the loader script.

## Going beyond

You can expand more functionality by using [`VRService`](https://create.roblox.com/docs/reference/engine/classes/VRService). Want people to throw things around? You can also use [`DragDetector`](https://create.roblox.com/docs/reference/engine/classes/DragDetector). `BestForDevice` DragStyle works well with VR.