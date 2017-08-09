**Welcome to the FreeCAD_assembly2 wiki!**

## FreeCAD_assembly2

Assembly workbench for FreeCAD v0.16+ with support for importing parts from external files.

### Intended work-flow:
* each part in the assembly is designed in its own FreeCAD file
* a separate assembly FreeCAD file is created
* parts are imported to this assembly file using the Assembly 2 workbench
* spacial constraints are then added to assemble the imported parts

### Features
* fixed position constraint
* circular edge constraint
* axial constraint
* plane constraint
* part importing
* updating of parts already imported

### Limitations
* Poor constraint solver which may fail or take excessively long for complicated assemblies
* undo and other similar features not supported