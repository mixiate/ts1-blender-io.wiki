In order to export an animation for The Sims 1 you will need to create a new track on one of the 5 skeletons that come with the game. It is a good idea to start from an existing animation and this will also give you an idea of how to set up and name the animations correctly.

You will need to create a new action for the animation. Name it in the format of "a2o-animation-name" for example.

You'll need to manually set the action's frame range, and add a "Distance" custom property.

![actioneditor](https://github.com/mixsims/ts1-blender-io/assets/167040362/646e8835-ef72-4cd2-a241-638421eb6c12)

You can add animation events on the timeline as pose markers. You will need to enable pose markers in the marker menu of the action editor.

![showposemarkers](https://github.com/mixsims/ts1-blender-io/assets/167040362/f9f38489-cd4f-45a9-8704-595b728fdbe6)

Markers should be named in the format of `<bone> <eventname> <eventvalue>`. You can have multiple events on one frame by separating them with `;`. See the picture above for an example. Markers have a length limit so it is possible to add multiple markers to a frame if you need to. 

You need to push the action down as an nla track. NLA tracks should be named like so:

![nlatracks](https://github.com/mixsims/ts1-blender-io/assets/167040362/44cfb3c6-08b6-4969-87a0-b8cd918a9cbc)

It is possible to have multiple animations in one file. Many of the animations that come with the game do this.