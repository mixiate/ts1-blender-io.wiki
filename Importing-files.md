## Extracting Files To Import
If you'd like to import files from The Sims in to Blender you'll first need to extract them from the far files. There are programs like [FarX](https://simfreaks.com/assets/zips/programs/FARs/FARx.exe) that can do this.

You'll need to extract the skeleton files from the game to be able to import any models, official or custom. The adult-skeleton.cmx.bcf and child-skeleton.cmx.bcf, along with the other base game models and animations can be found in the GameData/Animation/Animation.far file. Files from the expansions can be found in their respective far file.

In the addon preferences you can set the path to a folder that it will search in order to find and load all the skeletons, meshes, animations and textures referenced that are not in the same folder as the file being imported. It's best to extract all the game files to sub folders of this folder. Imported files don't always have to be in this folder.

![AddonPreferences](https://github.com/mixsims/ts1-blender-io/assets/167040362/0adb7167-f9b1-4040-b764-9394fb8a82e5)