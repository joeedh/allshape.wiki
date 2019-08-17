AllShape architecturally derives from post-2.5 Blender.  It implements a model-view-controller paradigm, but (like Blender) isolates the view from the model with a glue scripting language.  Object references are governed by a set of rules, to avoid memory/model corruption.

#The Model
The model is made up of DataBlocks.  DataBlocks are things like mesh data, scenes, scene objects, etc.  DataBlocks store other objects that "belong to them".  Blocks can reference each other (so long as they follow the relevant APIs), but **never child objects from other blocks**.

#The View
The view is made up of the 2D UI.  It communicates with the model via special object paths, which constitute the *controller*.  For example, to make a slider one might write something like this:

    ui.prop("mesh.verts.active.co[0]");


Note that **object paths reference a virtual object model**.  Since any UI requires a great deal of type information, a special wrapper API is created, based on the *user's perception* of the object model, not necessarily how the object model actually works.  



