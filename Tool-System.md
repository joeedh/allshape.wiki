#Intro
AllShape's tool system derives from post-2.5 Blender, with some added features.  Tools have typed inputs and outputs, can be interactive (modal) or standalone, and handle undo/redo.

#Undo/Redo
The undo system is implemented as a class hierarchy.  The simplest way to implement undo is save a copy of the current file every time the user executes a command.  This is implemented in the ToolOp abtract class, guaranteeing that undo works (if slowly) for all tools.  Other abstract classes derive from ToolOps but provide faster undo implementations (there's one for mesh tools, for selection tools, for transform/move/rotate/scale tools, etc).

#API
The tool system's API is planned for a refactor:

The API for defining the inputs/name/uidata/icons/etc of tools is extremely bad.  The plan is to replace it with a special static method:
    
    
    class SomeTool extends ToolOp {
        static method tooldef(return {
            name     : "Some Tool",
            api_path : "app.some_tool",
            inputs   : ToolOp.inherit({}), //if you want to inherit parent slots,
            outputs  : ToolOp.inherit({}), //wrap in ToolOp.inherit
            description : "The tooltip",
            icon     : Icons.SOME_ICON,
            is_modal : false, //does the tool have an interactive mode
        }}
    }
    
    
`data_api_opdefine.c` should be destroyed.