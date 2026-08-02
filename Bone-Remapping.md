Bone Remapping feature in Rx3Tools allows you to remap mesh bones from one skeleton to another. The Bone Remapping option is placed in `More Options` window. You can either select one of available conversion tables, or create your own.

Bone remap tables are stored as Unicode Text .txt files (UTF-16 LE with BOM, tab-separated, without header row). The file consists of 2 columns: first column is source bone name; second column is target bone name. You can use either MS Excel or Notepad++ in order to edit or create these files.

In this tutorial we will create a conversion table for FC 26 gloves. The target game is FIFA 16.

1. First we need to get a list of bones which affect the glove model, in both games. In order to do this, we will use a Blender script which copies vertex groups of selected object into clipboard:
```py
import bpy
vg_names = sorted([vg.name for vg in bpy.context.active_object.vertex_groups])
bpy.context.window_manager.clipboard = "\n".join(vg_names)
```
Run this script on FC 26 glove model and FIFA 16 glove model. Paste each list directly into MS Excel.
<img width="338" height="666" alt="image" src="https://github.com/user-attachments/assets/f454c1aa-c932-4e27-8b9a-88e3550738d9" />
<img width="356" height="660" alt="image" src="https://github.com/user-attachments/assets/a3a175fd-93de-4a76-b6a9-61982575bb8f" />.

Now our task is to map each FC 26 bone to respective FIFA 16 bone.
<img width="526" height="655" alt="image" src="https://github.com/user-attachments/assets/97b88c95-36ee-42f5-bbfd-3195dca29018" />

**Tip:** use Weight Paint mode in Blender to find out how each bone affects the mesh in each model.
<img width="1253" height="779" alt="image" src="https://github.com/user-attachments/assets/960820fc-083b-404b-9a0a-bc4ceb1c589b" />
