# Breakdown of each shader 

## Dissolve with emissive edge shader 

[Dissolve Effect Video](https://youtu.be/7y0gnhcWinw)

**Figure 1.** *Low dissolve effect.*

[Dissolve Effect 2 Video](https://youtu.be/NrBV3ZAjSMI)

**Figure 2.** *High dissolve effect with particle system.*

This shader creates a dissolve effect by gradually removing parts of the mesh while adding an emissive glow around the dissolving edge. I exposed parameters such as dissolve amount, edge size, glow strength and emissive colour so the effect can be easily adjusted and different material variants can be created without changing the shader itself. 

![alt text](image.png)
**Figure 3.** *Dissolve material blueprint.*

![alt text](image-1.png)
**Figure 4.** *Dissolve material parameters*


## Outline shader 

[Outline Effect video](https://youtu.be/0IkCiUb8s5s)

**Figure 5.** *Outline effect with 2 variations.*

This shader creates a stylised outline around objects using a post-process material and depth information from the scene. Parameters for the outline colour, thickness, amount and power can be changed through material instances, allowing different outline styles to be created without editing the main shader. Please note that the thickness of this shader cannot be below 1. 


![alt text](image-2.png)
**Figure 6.** *Outline material blueprint.*


![alt text](image-3.png)
**Figure 7.** *Outline material parameters.*