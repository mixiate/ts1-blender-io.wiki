Support for the The Sims Online is more limited than 1, but you can still import skeletons, and import and export meshes and animations.

How to use

    To import meshes or animations, first import the skeleton, then select it before importing a mesh or animation file
    Exporting will export all meshes, and all the animations in nla tracks of armatures.
    All vertices of meshes must be skinned to either 1 or 2 bones of the parented armature.
    Animation events are created as pose markers in the format of <bone> <eventname> <eventvalue>, with multiple on one frame separated by ;.

Known issues

    No textures are automatically imported.
    Mesh exporting is not very useful as is because no bnd or apr files are created. It could be possible to manually create these files.
