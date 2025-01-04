## Extracting Files To Import
If you'd like to import files from The Sims in to Blender you'll first need to extract them from the far files. There are programs like [FarX](https://simfreaks.com/assets/zips/programs/FARs/FARx.exe) that can do this but you can also bulk extract every far file using this [powershell script](https://gist.github.com/mixiate/54d2e4597fccc1deb4954e12f4232898#file-far-extractor-ps1).

Save the script as far-extractor.ps1, open powershell and use it like this (You will need to change the paths to the actual path to the script, sims installation and output folder you want):

`& "path/to/far-extractor.ps1" "C:\Program Files (x86)\Maxis\The Sims" "C:\Files\The Sims Extracted"`

It will make a complete copy of The Sims folder, and will then extract all the far files.

If you set the file search directory in the add-on preferences to this extracted folder, the add-on will be able to find and load all the skeletons, meshes, animations and textures used by the files being imported that are not in the same folder as the cmx/bcf file.

![AddonPreferences](https://github.com/mixsims/ts1-blender-io/assets/167040362/0adb7167-f9b1-4040-b764-9394fb8a82e5)