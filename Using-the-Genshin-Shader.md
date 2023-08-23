# Creating New Materials 
If your model comes with a material JSON ripped using Asset Studio, you can use the material generation script that comes with the shaders. 
You can do this by selecting all the jsons, right clicking, and choosing the `Generate GI Materials` script. This will generate a new material with all the properties and varients set properly. The only thing that wont be set are the textures, you will need to assign the textures yourself. 

# Modifying Material Properties
<!-- main color options -->
<details open>
  <summary><h2>Main</h2></summary>
<p align="left">
  <img src="https://github.com/Melioli/HoyoToon/assets/46613923/a087e4fe-ddcd-4a9b-a325-78f0872bef37" alt=""/>
</p>
  This is where you will find the Main/Diffuse texture and color options.
  <details><summary>Color Options</summary>
  There are 5 tint colors. Each of these are linked to either the material mask texture channels or the sub materials controlled by the light map alpha channel. You can find another foldout menu which contains the toggle for the material mask and assigning the texture. 
<p align="left">
  <img src="https://github.com/Melioli/HoyoToon/assets/46613923/b31e9f78-68c8-4908-8d76-e950b84df28f" alt=""/>
</p>
</details>    
  <details><summary>Alpha Options</summary>
  In here you will find a drop down menu that changes how the diffuse alpha texture is used. Either its set off, set to be used as the transparency ,or set to be used as an emission mask. 
<p align="left">
  <img src="https://github.com/Melioli/HoyoToon/assets/46613923/d0bd45ff-6b1b-4d3c-9e1c-52dcef672772" alt=""/>
</p>
  <br>You can also find a slider that controls the alpha cutoff value.</br>
  </details>
  <details><summary>Details Options</summary> This is where you can toggle on or off the extra detail lines that are stored in the normal maps blue channel. You can control the smoothness and thickness with the sliders.
  <br> The Texture Line Distance Control XYZ values correspond to the scales at certain distances. X = far, Y = mid, Z = near.
  <br> Texture Line Color changes the detail line colors. 
<p align="left">
  <img src="https://github.com/Melioli/HoyoToon/assets/46613923/77eb479f-7012-430a-8576-da0daf5e1dfe" alt=""/>
</p>
 </details>
  <details><summary>Material IDs</summary> Here you will find the options for turning on or off the different sub materials within in one material. There are at most 5 being used at once, with 4 being toggleable.
<p align="left">
  <img src="https://github.com/Melioli/HoyoToon/assets/46613923/c1bbd9f5-35b5-42dd-8fcc-33bb22efa549" alt=""/>
</p>
</details>
</details>

<!-- Normal Map -->
<details open>
  <summary><h2>Normal Map</h2></summary>
  Normal Mapping options:
  <br>You can toggle the normal maps on or off, turn of </br>

</details>
<!-- Lighting Options -->
<!-- Reflections -->
<!-- Outlines -->
<!-- Special Effects -->