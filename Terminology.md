

# Patch

Also known as: Surface Patch, Bezier Patch, NURBS Surface (_with bezier interpolation_)

A patch is made up of 2 parts, the **control points** and the resulting **tessellated mesh**.
The control points are the parts that the user (you) interacts with in the editor. The tessellated mesh is the visual result you see, i.e the final polygons.<br>
Patches use fancy and complicated math to turn the points into smooth surfaces. Perfect for SSX levels. Luckily you don't have to worry about the math. It's all done in the background!<br>
That being said, you may find that patch editing is not that intuitive at first. If you want to give the best experience to the player you need to make sure to follow the best practices.

<!---
"Once you have learned the terminology, check out the tutorial page:"
TODO: Link the tutorial page.

TODO: Alignment/Continuity section
-->

Recommended to learn:<br>
\- Bezier curve editing

## Types

<img width="139" height="83" alt="image" src="https://github.com/user-attachments/assets/2a7fb0b4-a9a7-44fe-80b1-ee1752f2a47d" />

### Surface Patch
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/ed2cb7d9-24f6-48c9-9d88-1abb8ff233cd" /><br>
This is Blender's built-in patch type. It allows free control over all points and extruding in both U and V.<br>


Limitations:<br>
\-Notice how the edge of the left surface patch has a ramp? That is an incorrectly tessellated mesh. If exported it would look like the one on the right in game.
<img width="703" height="364" alt="image" src="https://github.com/user-attachments/assets/304ca6c9-791e-413f-aaa8-274d65af9d88" /><br>
\- No automatic alignment. You will have to select all the points surrounding the edge of a segment if you want smooth continuity.<br>
For example. If you wanted to create a hill on figure A. You would have to select the 6 points between the segments (figure B). Then move them up (figure C).<br>
<img width="601" height="308" alt="image" src="https://github.com/user-attachments/assets/64aa10bd-21cc-40f1-88ed-706135b0a01e" />


### Control Grid
<img width="228" height="200" alt="image" src="https://github.com/user-attachments/assets/f1d92471-c445-416c-9c9d-6f25d60532f3" /><br>
This is a custom object type in BXTools. It allows free control over all points but it does not support extruding.

Overall this is a very limited patch type. If you know 3D modeling you may find some use in it.

### Spline Cage
TODO
<br>


<img width="583" height="524" alt="patch" src="https://github.com/user-attachments/assets/29f2b1c2-d702-454f-af0c-0f564b9abdd5" />

As you can see from this image, Patch Objects can hold multiple Patch Segments. In this case there's 2 segments in 1 object.<br>
Note that this image shows the "Spline Cage" patch type.

