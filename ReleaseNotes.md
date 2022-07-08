# Release notes - Cats 0.20.0

## CATS Bake:
- **Multi-platform** baking in one go! Most of the differences in how Bake handles different platform all have to do with texture packing and Normal map generation, which are the fastest/easiest steps. So now you can generate all platforms in one go, in just about the same amount of time! Presets have been added to target different performance levels, which should speed up experimentation.
- Add '**Optimize Static Shapekeys**' - when a shapekey is active, it adds to the GPU cost based on how many vertices are in that mesh, regardless of how many are active. These changes split shapekey-affected geometry into their own mesh, cutting your avatar's GPU skinning cost significantly.
- Add **postprocessing filters** to Baked images - Uses OpenImageDenoise to denoise raytraced renders (Ambient Occlusion, realtime emit) and sharpening on resampled bakes, improving end quality.
- Automatically remove any geometry selected by an inverted Mask modifier, letting you remove e.g. body areas under clothes without harming your model.
- Optionally merge twist bones on export (for platforms which don't support constraints)
- Add experimental **Garry's Mod export** - CATS will take care of all of the texture/bone/model conversion and PBR to specular workflow, allowing you to bring your model as a playermodel into Garry's Mod! (experimental as the API can fail sporadically, so you may need to try multiple times.) - _Thanks, @989onan!_

![](https://media.discordapp.net/attachments/458749107780059137/941826394915225710/unknown.png?width=400&height=500)

- Some fixes for Avatars 3.0
- Add **Solid Material Optimization** - when some, but not all of your materials only use a solid color, this will squeeze them into a single color square on the output UV map, potentially saving you significant UV space. - _thanks, @989onan!_
- Tighten UV boundaries, adding a few % worth of more texture space - _thanks, @989onan!_
- Made Smart Project angle configurable - _thanks, @989onan!_
- Add **Second Life support** - Bake will handle the PBR to Specular workflow, bone translation, export, and LODs, allowing your avatar to be exported as-is into Second Life!

![](https://cdn.discordapp.com/attachments/989704024792109116/994753232968634459/unknown.png)

- Fix issues with hidden geometry
- Update Prioritize Head/Eyes to only target eyes, and be on by default.
- Add **'Prop Bone' generation** - you can now create toggleable clothes/props at only the existing cost of 1 material, plus some additional GPU skinning cost for extra bones. The props end up weighted to the new bones, and an animation is generated for shrinking/disabling them and vice versa. Fully toggleable clothes/props **on Quest**!
- Add a number of warnings for Bake: these will show up at the bottom of the panel, and warn you ahead of time of some common issues that can occur.
- Pack Ambient Occlusion into Metallic 'Green' channel: Simply drop the 'metallic' map onto both slots for your avatar, save a whole texture!
- Warn if GPU rendering isn't set up in system settings
- Support for UVPackmaster3 - __thanks, @PikaChokeMe!__
- Switch viewports to 'material preview' after baking, so you see the result correctly
- Delete old CATS Bake folder when baking
- Add **Indirect Diffuse** baking option - this will bake refected indirect light in the Diffuse pass, then screen it on top of your existing Diffuse texture. This can add a ton of realism when used in tandem with Ambient Occlusion! This also incorperates Subsurface Scattering, letting you

![](https://cdn.discordapp.com/attachments/989704024792109116/994761909582704710/unknown.png)
![](https://cdn.discordapp.com/attachments/989704024792109116/994762069360517221/unknown.png)

- Revamp the way Bake tweaks materials to bake the passes correctly, which should avoid a number of prior issues.
- Re-apply Armature transforms after baking, then inverse-apply the original transform, so the 'scale' matches the original. This should fix issues with pre-existing animations!
- Attempt to preserve the original Armature and Mesh names when baking, so more animations work out of the box.
- Slight optimization to Bake texture packing - it now does the math using Numpy instead of native python, which saves some copying cost (and makes it a lot more readable)
- Ability to **Bake height/displacement maps** - Also called 'Parallax maps', these are natively supported by the Unity Standard shader, and add real 3d surface effect to meshes. These can look odd at extreme angles, but work great for fur detail/etc.

![](https://cdn.discordapp.com/attachments/989704024792109116/994763921930068078/unknown.png)

- Add option to **'Copy Only'** some meshes, letting you keep an existing mesh/material (such as transparent eye overlays) during export.

![](https://cdn.discordapp.com/attachments/989704024792109116/994764426240602132/unknown.png)




## Custom Model Creation:
- Add 'fit clothes', a method for projecting a models weights outward onto clothing, creating 'perfect' weighting (will never clip unless it can't be avoided)

![](https://cdn.discordapp.com/attachments/989704024792109116/994756732423254156/unknown.png)

![](https://cdn.discordapp.com/attachments/989704024792109116/994756853823193168/unknown.png)

- Introduce Generate Twistbones: an instant way to generate helper bones that prevent joints from shrinking when twisted, for a more natural look. Tutorial here: https://github.com/absolute-quantum/cats-blender-plugin/wiki/5-Minute-Twistbones

![](https://github.com/absolute-quantum/cats-blender-plugin/wiki/assets/twistbones.gif)

![](https://github.com/absolute-quantum/cats-blender-plugin/wiki/assets/twistbones2.gif)

- Integrate **"Immersive Scaler"** by Triazo - this tool allows you to automatically scale your armature to try to comfortably match VRChat's preferred dimensions, making your knees and elbows match their real positions. More info here: https://github.com/triazo/immersive_scaler - _thanks, @triazo!_
- Add **Digitigrade Legs tool** for generating parallelogram-style digitigrade leg bones, for real digitigrade movement. See here: https://www.youtube.com/watch?v=yY_gnDVhyHQ - _Thanks, @989onan!_

## Misc:
- Update mmd_tools to v2.3.0
- Introduce **'Repair Broken Shapekeys'**, a button that tries to repair shapekeys corrupted by some blender operations by recreating your original basis
- Add Second Life, Garry's Mod bone translation options
- Optimize Shape Key handling - _thanks, @Mysteryem!_
- Hide legacy panels by default (eyetracking, which was only relevant for Avatars 2.0)
- Add **support for Blenda models** - _thanks, @989onan!_
- Check known blender versions, warn if you're using something we haven't explicitly tested
- Add **MMD animation** importer script - _thanks, @989onan!_
- Add checkbox to armature merger for disabling shape key cleanup - _thanks, @AtryFox!_
-

## Fixes:
- Fix typo causing KeyError
- Fixed several Google Translate errors
- Fixed MMD shaders with no textures not working, ensure objects using an armature always end up parented to that armature
- Update Material Combiner link
- Export issues with Blender 3.1 - _thanks, @Moustik06!_
- Update and improve unit tests
- Rewrite PoseToRest operator to correctly affect shapekeys with any pose - _thanks, @Mysteryem!_
- Work around blender bug causing weird seams in renders
- Resolve UI issues when dealing with a huge number of shape keys - _thanks, @989onan!_
- Fixed tuple into list causing potential lag - _thanks, @989onan!_
- Fix issue with armature.py - _thanks, @Amoenus!_
- Fix implicit string concatenation found in list - _thanks, @saturday06!_
