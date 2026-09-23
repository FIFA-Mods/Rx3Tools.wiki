When converting models from one game to another, you may encounter a situation where they have different poses. In order to resolve this problem, Rx3Tools offers a helper function called "Pose Change".

For the tutorial, we will take GK gloves model from FC 26 and will convert this model to FIFA 16, using "Pose Change" helper function.

1. Load FC 26 gloves model into Blender. Without any edits, export it to `gkglove_26to16_from.fbx` into `<Rx3Tools folder>/data/poses` folder.

2. Load FIFA 16 gloves model into Blender. You can see there are differences in model poses.
<img alt="1" src="https://github.com/user-attachments/assets/ae61ff9e-6c4b-4876-8ba1-38d5d3dbb2e2" />

2. We will edit FC 26 pose to match FIFA 16 pose. In order to do this, select FC 26 skeleton and switch to Pose Mode. Move and rotate influental bones (LeftForeArm, LeftHand, and other) to match FIFA 16 pose.
<img alt="2" src="https://github.com/user-attachments/assets/31f7e7ab-a83b-4854-be41-cdede065130b" />

3. When done, apply the pose (still in Pose Mode, go to `Pose` -> `Apply` -> `Apply Pose as Rest Pose`)
<img alt="image" src="https://github.com/user-attachments/assets/48bd02d5-2e6b-4dde-a5a3-3ca9f3a480e1" />

4. Delete FIFA 16 model - and export the edited FC 26 model to `gkglove_26to16_to.fbx` into `<Rx3Tools folder>/data/poses` folder.
<img alt="3" src="https://github.com/user-attachments/assets/ab4defa3-33e6-4c25-a580-270f3132b4a1" />

5. In Rx3Tools, open "More Options" window - you will see a new item `gkglove_26to16` in the "Pose Change" combobox.
<img alt="4" src="https://github.com/user-attachments/assets/43e43ac6-33ed-489f-a351-b70dc71d4ac7" />

**Note:** At this state, it's expected that the source model still uses FC 26 skeleton. In order to get proper FIFA 16 skeleton and bones on the FC 26 model, we can use the [Bone Remapping](https://github.com/FIFA-Mods/Rx3Tools/wiki/Bone-Remapping) feature.

6. Using our created pose, we can convert any FC 26 glove model to FIFA 16.

<img alt="image" src="https://github.com/user-attachments/assets/3ee5f36f-9278-4b54-8e86-76294c8a8d79" />
