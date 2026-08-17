## How to deal with errors
When you get this error message

<img width="396" height="307" alt="image" src="https://github.com/user-attachments/assets/795ae2b2-05b0-4827-9fd5-2cda5ca1705e" />

You need to do what it says - enable the Blender console to see the actual error trace. When the console is enabled, you can see two windows when you hover the Blender icon on the taskbar with your mouse, the first is Blender itself, and the second is the Blender console


https://github.com/user-attachments/assets/09d56f74-44aa-41ff-9eca-da6a77a63497

With this error, you can go to our Discord server and ask for help in the support channel, or go to [GitHub Issues](https://github.com/Brachi/albam/issues) and create a new bug report

## Technical limitations of MTFramework games

### Polycount

The short answer is 65535 vertices per mesh group. What is a mesh group? That's a few meshes with the same `vertex format` value that are located one after the other in the list. The game merges them into one chunk. In the case of MTFW 2.0 games, it's easy to control by splitting this mesh group by a mesh-separator with a different `vertex format` value. Like 1 triangle mesh with "Bridge"(invisible in game) vertex formats can fix almost everything.
For MTFW 1.5 (DMC4, RE5), it's way trickier because they have only 2 vertex formats for skeletal meshes: vskin(1-4wt) and vskinex(8wt)

<img width="514" height="482" alt="mesh_grouping" src="https://github.com/user-attachments/assets/b8cf5268-968b-46a1-b6af-e1fa52de3bfe" />

For MTFW 2.0, setting the vertex format is pretty straightforward - it's here in Albam properties for the mesh tab

<img width="378" height="408" alt="image" src="https://github.com/user-attachments/assets/b5eea2ea-ee4b-4ece-a1aa-75c579f86d5f" />

For MTFW 1.5, the vertex format is set in 3 places `vtype` and `vskin` in the material tab, and `vdec` in the mesh tab. Those values will enable 8wt vertex format

<img width="1065" height="442" alt="mod156_8wt копія" src="https://github.com/user-attachments/assets/ca223648-8aa0-41b9-8abe-af8bb683550f" />

### Texture map size
There is no hard limit, but there is a recommendation not to use maps bigger than 2048x2048 pixels. You will not see a 4k texture on the screen (the game will use mipmaps in most cases), but this will certainly add some instability for a 32-bit game


