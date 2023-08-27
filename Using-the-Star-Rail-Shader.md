# Creating New Materials 
If your model comes with a material JSON ripped using Asset Studio, you can use the material generation script that comes with the shaders. 
You can do this by selecting all the jsons, right clicking, and choosing the `Generate HSR Materials` script. This will generate a new material with all the properties and variants set properly. The only thing that wont be set are the textures, you will need to do that yourself. 

![HoyoToon_GeneratingMaterials](https://github.com/Melioli/HoyoToon/assets/46613923/aead773d-69cb-4f44-8ac9-5d1d676b70fe)

# Modifying Material Properties
The shader comes with a lot of properties for you to modify and play around with yourself. 
## Choosing Material Types
For Star Rail there are 4 types of material types: `Base`, `Face`, `EyeShadow`, & `Hair`. Selecting certain material types will automatically set the rendering options for you. This is to ensure that the stencils are correctly set up. 

## Main
This section is where you will find the properties of the shader that control the overall appearance of the material colors. 
<br> `Diffuse Texture:` This is the main color texture for the material. 
<br> `Light Map Texture:` This is the Light Map texture which a rgba texture that contains 4 masks: `Red`: Rim Light Mask, `Green`: Hand-Painted Shadow mask, `Blue`: Specular threshold,`Alpha`: Material ID mask.
<br> `Enable Material LUT:` Turns on or off the usage of the material LUTs. These are textures that encode certain material properties into a texture.
<br> `Environmental Lighting Strength:` This slider controls the influence the Main directional light and 4 closest point lights have on the material.

### Alpha Options 
<br> `Enable Transparency:` Turns on or off using the alpha channel of the diffuse as standard transparency. 
<br> `Enable Alpha Cutoff:` Turns on or off alpha clipping. 
<br> `Alpha Cutoff value:` Slider that controls the value to test the alpha channel against. 

### Color Options
<br> `Front Face Color:` RGB Color picker, color tint for the front facing polygons.
<br> `Back Face Color:` RGB Color picker, color tint for the back facing polygons. 

https://github.com/Melioli/HoyoToon/assets/46613923/11ea518b-9005-4d9e-a9fe-a1173f666eb1

## Face
This menu will only appear if your material type is set to Face. This contains the necessary options to control the face shading.
<br> `Face Map Texture:` Texture slot for the Face Map Texture. Red: unused, Green: Stencil Face mask, Blue: Nose Line mask, Alpha: Face SDF.
<br> `Face Expression map:` Texture slot for the face expression map. Red: Cheek Blush, Green: Shyness, Blue: Shadow. 
<br> `Nose Line Color:` RGB Color picker, controls the tint of the nose line
<br> `Nose Line Power:` Nose line blend rate. 
<br><h4>Face Expression</h4>
<br> `Expression Cheek Color:` RGB Color picker, cheek blush color tint. 
<br> `Expression Map Threshold:` Slider that controls the amount of the blush mask that is used. 
<br> `Expression Specular Intensity:` Slider that controls the amount of the brightest part of the blush mask that is used. 
<br> `Expression Cheek Intensity:` Slider that controls the overall blend rate of the blush expression. 
<br> `Expression Shy Color:` RGB Color picker, shy expression color tint. 
<br> `Expression Shy Intensity:` Slider that controls the overall blend rate of the shyness expression. 
<br> `Expression Shadow Color:` RGB Color picker, shadow expression color tint. 
<br> `Expression Shadow Intensity:` Slider that controls the overall blend rate of the shadow expression.
<br> `Up Vector | XYZ:` This controls the upward facing vector direction for the face. It will be different depending on how you exported your model.
<br> `Forward Vector | XYZ:` This controls the forward facing vector direction for the face. It will be different depending on how you exported your model.
<br> `Right Vector | XYZ:` This controls the right facing vector direction for the face. It will be different depending on how you exported your model.

![image](https://github.com/Melioli/HoyoToon/assets/46613923/a847f876-783e-4b51-9ff8-0f8a933438ff)

## Hair
This category will only show up if you have the material type set to `Hair`. 
<br> `Solid At Sides:` Turns on or off fading effect of the hair. 
<br> `Hair Blend Silhouette:` Overall silhouette blend rate for the hair. 

## Lighting Options
These are where the general shading options are, `Shadow` & `Rim Light`.
### Shadow
<br> `Warm Shadow Ramp | 8 ramps:` Texture slot for the warm shadow ramps.
<br> `Cool Shadow Ramp | 8 ramps:` Texture slot for the cool shadow ramps. 
<br> `Shadow Ramp:` Slider that controls the overall shadow area width. 
<br> `Shadow Color:` RGB Color picker, the shadow color for the face. 


### Rim Light
Star Rail uses a screenspace effect for its main set of rim lights. 
<br> `Rim Light Use LightMap.r:` Slider that controls the influence the rim light mask has. 
<br> `Rim Intensity:` Controls the rim light intensity. 
<br> `Global Rim Intensity:` Another way to control the rim light intensity.
<br> `Rim Width:` Controls the overall rim light width for the material.
<br> `Rim Offset:` Offsets the uv position for the rim light calculation. 
<br> `Global Rim Light Offset | XY:` Another way to offset the uv position for the rim light calculation. 
<br> `Rim Light Color 0-7:` RGB Color picker, controls the color tint of the rim light. 
<br> `Rim Edge Softness 0-7:` Slider that controls edge softness of the rim light. 
<br> `Rim Type 0-7:` Slider that controls the blend mode of the rim light. 
<br> `Rim Dark 0-7:` Slider that controls the Rim Light Shininess exponent. 

https://github.com/Melioli/HoyoToon/assets/46613923/90a5bb8d-b60e-4f9a-ab12-fe0ac551435e


## Specular
<br>`Global Specular Color:` RGB Color picker , controls the overall color of the specular.
<br>`Global Specular Intensity:` Controls the overall specular intensity.
<br>`Specular Color 0-7:` RGB Color picker, 
<br>`Specular Shininess 0-7:` Slider that controls the specular highlight exponent per sub material. 
<br>`Specular Roughness 0-7:` Slider that controls the edge softness per sub material.
<br>`Specular Intensity 0-7:` Slider that controls the specular intensity per sub material. 

https://github.com/Melioli/HoyoToon/assets/46613923/121c3aab-3df9-44f0-9eb8-c5457625661c

## Stockings
<br>`Enable Stockings:` Turns on or off the stocking shading. 
<br>`Stocking Range Texture:` The texture slot for the stocking texture. 
<br>`Stocking Color:` RGB Color picker, main stocking color tint
<br>`Stocking Darkened Color:` RGB Color picker, darker stocking tint
<br>`Stockings Power:` Slider that controls the darkened stocking rim exponent 
<br>`Stockings Rim Width:` Slider that controls the darkened stocking rim width. 
<br>`Stockings Lighted Intensity:` Slider that controls the intesnity of the dark color.
<br>`Stockings Texture Intensity:` Slider that controls the intensity of the tiled roughness texture
<br>`Stockings Lighted Width:` Slider that controls the width of the lightened stocking area

https://github.com/Melioli/HoyoToon/assets/46613923/33489991-db76-4e6d-ac6c-89573a0a7b62

## Special Effects
### Emission
<br>`Enable Emission:` Drop down menu with three options: `Off`, `Ingame`, & `Custom`. `Off` disables the emission completely. `Ingame` forces the shader to use the ingames emission logic. `Custom` enables the shader to use a custom emission texture. 
<br>`Emission Texture:` This option only shows up if you have the emission type set to `Custom`.
<br>`Emission Color Tint:` RGB Color picker, controls the tint of the emission color. 
<br>`Emission Threshold:` Slider that controls the amount of the emission mask to use. 
<br>`Emission Intensity:` Controls the overall intensity of the emission.

https://github.com/Melioli/HoyoToon/assets/46613923/f70b3983-2412-43a4-9d76-c4debc4d1e9d 

## Outlines
<br>`Enable FOV Scaling:` Turns on or off use of FOV scaling on the outlines. 
<br>`Outline Width:` Slider that controls the oultine width. 
<br>`Outline Scale:` Slider that controls the outline scale. 
### Outline Color
<br>`Face Outline Color:` RGB Color picker, the color of the faces outline.
<br>`Outline Color 0-7:` RGB Color picker, controls the color of the outlines per sub material.
### Lip Outlines
<br>`Lip _Outline Show Start:` Slider that controls the scale of the face lip line.
<br>`Lip _Outline Show Max:` Slider that controls the scale of the face lip line.
<br>`Lip _Outline Show Start:` Slider that controls the scale of the face lip line.
<br>`Lip _Outline Show Max:` Slider that controls the scale of the face lip line.
<br>`Outline Fix Star Side:` Slider that controls the scale of the face outline from the side.
<br>`Outline Fix Star Front:` Slider that controls the scale of the face outline from the front. 
<br>`TurnOn Temp Lip Outline:` Slider that whether or not ot use the temporary lip outline. 

## Render Options:
<br>`Cull Mode:` Culling mode
<br>`Source Blend:` Source blending factor
<br>`Destination Blend:` Destination blending factor
<br>`Stencil Pass OP A:` Stencil pass OP for first stencil layer
<br>`Stencil Pass OP B:` Stencil pass OP for second stencil layer
<br>`Stencil Compare Function A:` Stencil pass compare function for first stencil layer
<br>`Stencil Compare Function B:` Stencil pass compare function for second layer
<br>`Stencil Reference Value:` Stencil reference compare value.