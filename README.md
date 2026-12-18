# Stylised-shader-and-VFX-Mini-pack-

## Project summary 

Itch link - https://starcreations.itch.io/mini-shader-project

This project has been made for the technial artist studio test. I have chosen to display the two shaders I have made along with a particle system inside a small forest scene with unicorns as the props. I have included 3 unicorns in this scene, one which uses a very low dissolve effect over the period of 5 seconds when the key 'f' is pressed, another to show the outline shader and the final one which has a high dissolve effect when the key 'f' is pressed and particles swirl around it. You can also change the outline shader using the keys '1' and '2' to show a thin pink outline or a thick purple outline. 

## How to run / controls 

- Open the .exe file in the build folder 
- Click on the screen when it loads and press 'f' key to trigger dissolve effects (there is a slight delay between each dissolve effect)
- press '1' for pink and thin outline 
- press '2' for purple and thick outline 

## Task status 

- Dissolve with emissive edge shader (Complete)
- 2 variations of dissolve shader (Complete) - One low dissolve, one high dissolve 
- Outline shader (Complete)
- 2 variations of outline shader (Complete) - One pink and thin, one purple and thick 
- Particle system using the dissolve effect (Complete)
- Clearly named parameters for each shader (Complete)
- Performance requirements (Not met)

## Known issues 

- The grass material on the ground has a jitter effect 
- Slight lag 

## Performance outcome + costs 

Video of performance data - https://youtu.be/iSj-7pmfRuQ 

The performance outcome was 15-20 fps and 60-80 ms which is below the required performance data for this brief. This is due to the outline effect as it uses a post process volume which is adding the outline to the whole world causing a significant increase in performance. This effect is also running across the scene and sample scene depth multiple times throughout. The dissolve and particle system are quite low in cost as they are only on two objects and have a short life span. If I had more confidence to explore creating the outline shader in a different way this may have increased optimisation for this effect and met the required performance data needed. 

## Assets credits 

- Unicorn fab asset - https://fab.com/s/1a6a521b5648
- Tree fab asset - https://fab.com/s/492f1772d78b 
- Bush fab asset - https://fab.com/s/fd2b11dc129c 
- Grass material fab asset - https://fab.com/s/44ba4f7365a2 

## Hours spent 

- 10 hours on the project + build
- 4 hours on the documentation 


