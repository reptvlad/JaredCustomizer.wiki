**Page for listing all of the implemented and potential features which we might want/would like to have, as well as technical details regarding implementation of those**

***
**Implemented:**

Base customization (prototype) - logic for changing textures, colors and meshes on the model in the extendable manner.  
For textures, uses texture2D array for texture sampling, allowing to use a single texture, greatly improving on management of potential options (as having dozens of texture files the further the development goes on is likely to become overwhelming fast).  
For meshes and colors, very simple edit logic with passing values from color picker and pre-made array with meshes (_this one could use improvement, as currently it just specifies hard paths within the project structure, making it inconvenient to expand, which will become a problem with addition of a ton more options_).  
***
**TBD:**

Photo mode (prototype).  

SK and animation - Jared right now is lifeless, rigging and animating the model would help make it look more pleasant, as well as allow to add poses, greatly improving customization options.  

Body shape changes - ties into previous point, as it wouldn't make sense to first do this and then SKs (as it would require remaking it pretty much).    

Background scenery - customization of background, from simple images/full color to possible full 3D scenes.  

Expanded base customization - ability to change colors of the textures themselves, allowing to change things like color of the lineart or eyes, to fit better with other color change options and such.  

Customization database - all options are more or less "hardcoded" in the prototype, meaning some options require additional manual specification of assets, linking and so on. Database of all customization options would allow for a script which just automatically fills out the menus and options, based on the values in the db.  

(nice to have) Custom import - support for import/modding in of external texture and models. More or less self-explanatory, people can put their own stuff into customizer if they want something more of "their own". Additionally, can make the app easier to support going on, as updates could be done as "content packs" on top of the base program, instead of requiring to redownload it every time.  

(nice to have - suggestion by Ikxi) Custom postprocess shaders - ties into previous feature, only expanded to accept custom written shader for post-process a-la ReShade, just with direct support in the app.

(nice to have) 2D animated eyes and mouth - currently only simple texture swaps are possible, meaning that expression customization is quite limited, with either just "plain" options which stare directly in front with the two thousand yard stare for all of them, or having dozens, if not a hundred, of possible positions, including for possible different eyeshapes. Rigging those to have essentially 2D animations akin to Live2D would greatly expand customizability, and genuinely would elevate the project a lot.  
Now, the obvious issue is the increased complexity - as it would mean that it's not only animated, but also the animation would need to support customization itself, which increases difficulty likely tenfold.  
As for now, the reference to how it might work is this https://www.youtube.com/watch?v=ujNzklKkkZ8  
Something to tackle and discuss once the project is further along in development.  

(nice to have) "Irregular" Z depth sorting - basically make a "physically impossible" rendering of the head, similar to how Live2D Jared's head behaves (while there it's basically due to trying to imitate how several inline 3D spheres might rotate around, for this project it would be pretty much a stylistic choice for "oh shit, that's cool" value).