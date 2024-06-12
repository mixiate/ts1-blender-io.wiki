To export a mesh for The Sims 1 you'll have to make sure it is set up correctly. An easy way to see how is to import a skin from the game.

The addon exports meshes that are in collections. Whilst it is possible to export a file with more than one collection in it, as far as I know the files that came with the game only ever contain a single collection which is named the same as the exported file. I don't know if this is necessary or not.

Each mesh in the collection needs to be named like so:
```xskin-<collection name>-<bone name>-<mesh name>```

The mesh name can be anything. The bone name needs to be the same as a custom "Bone Name" property of the mesh. You need to add a new custom string property to each mesh with the name of the root bone that the mesh is attached to. There is also a "Censor Flags" property which is optional as it is only non zero for a few specific meshes.

![exportmeshsetup](https://github.com/mixsims/ts1-blender-io/assets/167040362/383b884d-926a-467e-9f70-4b84d6e4f57e)

Every mesh must be skinned to one of the 5 skeletons that come with the game. Every vertex must be in at least 1 vertex group, and all vertex groups must be named after the bones in the skeleton. The maximum amount of vertex groups a vertex can be in is 2, as the game only supports blending between 2 bones.

![vertexgroups](https://github.com/mixsims/ts1-blender-io/assets/167040362/2b98bf50-3a44-4b7d-ae22-dcfe24d7032d)

The default texture name is taken from the material in the first slot of the object.