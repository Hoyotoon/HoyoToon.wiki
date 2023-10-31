# Setting up your unity project
The shader requires that your unity project use the built-in render pipeline as well as setting the color space to linear rather than gamma. 
You can change the color space setting here: **Edit > Project Settings > Player > Other Settings > Color Space**

![image](https://github.com/Melioli/HoyoToon/assets/46613923/63c50afb-3e5a-4de0-b93e-a3d2d964b38f)


# Texture import settings
To ensure the shader works properly textures have specific import settings:

| Texture | sRGB | Non-Power of 2 Scaling | Generate Mip Maps | Wrap Mode | Compression |
| :-----: | :--: | :--------------------: | :---------------: | :-------: | :---------: |
| Diffuse |  On  |       Leave as is      |        Off        |  Repeat   |     Off     |
| Light Maps | Off |       Leave as is      |        Off        |  Repeat   |     Off     | 
| Stockings | Off |       Leave as is      |        Off        |  Repeat   |     Off     | 
| Shadow Ramps | On |     Leave as is      |        Off        |   Clamp   |     Off     | 
| Specular Ramps | Off |  Leave as is      |        Off        |   Clamp   |     Off     | 
| Normal Maps | Off |     Leave as is      |        Off        |  Repeat   |     Off     | 
| Metal Maps | On |     Leave as is      |        Off        |  Repeat   |     Off     | 
| MaterialIDValuesLUT | Off | None |        Off        |  Repeat   |     Off     | 
| Weapon Pattern <br>(**Eff_WeaponsTotem_Grain_00.png**)</br> | Off | Leave as is | Off | Repeat | Off |
| Weapon Dissolve <br>(**Eff_WeaponsTotem_Dissolve_00.png**)</br> | Off | Leave as is | Off | Clamp | Off |
| Scan Pattern <br>(**Eff_Gradient_Repeat_01.png**)</br> | Off | Leave as is | Off | Repeat | Off |

# Generating Secondary normals for outlines
Both Genshin and Star Rail often use a secondary set of normals as the outline factor. Along side the shader, there is a script for generating them and storing them inside the tangent data block.

https://github.com/Melioli/HoyoToon/assets/46613923/eb85e50d-9448-436b-aa7b-3b9e52c3ae68

# Keeping Rim Lights intact for HSR and GI models in all VRChat worlds
To make sure that your model keeps their rim lights intact when entering all worlds in VRChat, you will need to attach a directional light to your character model. You can do this by dragging and dropping the `AvatarLight` prefab onto your model. You can find this prefab in the `Dependencies` folder.
![image](https://github.com/Melioli/HoyoToon/assets/46613923/78b0b003-124a-42bf-82b9-6c0541584deb)


# Setting FBX import settings
  
> This is only accurate for datamined assets.

Hoyoverse models require a simple setting changes to make sure the shading and everything is will work correctly. If you do not set the correct settings many things such as rimlights and outlines may not work correctly.
Make sure to set the following settings on your FBX import settings:
* **Scale Factor: 100**
* **Read/Write: Enabled** This way you will have your generated tangents mesh inherit it.
* **Legacy Blend Shape Normals: On** 
Apply all changes.

https://github.com/Melioli/HoyoToon/assets/31974197/74ebea31-237f-4f51-af37-2d07aee478c5