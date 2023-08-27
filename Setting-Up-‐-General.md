

# Setting up your unity project
The shader requires that your unity project use the built-in render pipeline as well as setting the color space to linear rather than gamma. 
You can change the color space setting here: **Edit > Project Settings > Player > Other Settings > Color Space**
![image](https://github.com/Melioli/HoyoToon/assets/46613923/95016d62-b4fe-4024-b4ec-4a50400cd853)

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
| MaterialIDValuesLUT | Off | None |        Off        |  Repeat   |     Off     | 
| Weapon Pattern <br>(**Eff_WeaponsTotem_Grain_00.png**)</br> | Off | Leave as is | Off | Repeat | Off |
| Weapon Dissolve <br>(**Eff_WeaponsTotem_Dissolve_00.png**)</br> | Off | Leave as is | Off | Clamp | Off |
| Scan Pattern <br>(**Eff_Gradient_Repeat_01.png**)</br> | Off | Leave as is | Off | Repeat | Off |

# Generating Secondary normals for outlines
Both Genshin and Star Rail often use a secondary set of normals as the outline factor. Along side the shader, there is a script for generating them and storing them inside the tangent data block.

https://github.com/Melioli/HoyoToon/assets/46613923/91a98f71-b39e-4f34-ba27-7c44f16a53dc


 
