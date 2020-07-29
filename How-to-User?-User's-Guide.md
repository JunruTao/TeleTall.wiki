### :white_circle: User's Program Guide

##### 💡 1.Start: Viewport and Window
|<sup>:notebook: notes:</sup>|
|:---|
|The viewport on the left is called `TelePad` which is the context for holding and creating `Tele-Nodes` and their connections; the one on the right is `Tall` viewport2D, rendering the geometries. Once OpenGL is introduced, a GL-3D viewport will replace `Tall`.|
  * 🖱️`Left mouse button`: click and drag to **move assets and UI elements**.
  * 🖱️`Right mouse button`: click and drag to **nevigate** around the viewport space; 
  * 🖱️`Middle mouse wheel`: scrole to **zoom in / out** `Tall` viewport space; 
  * ⌨️"`H`" key, to **'home'** the viewport grid back to its origin (0,0).
  * ⌨️"`F`" key, to **'Frame'** all the geometries or nodes to the screen centre.
    * >  they all works for both viewport: `TelePad` (node viewport) and `Tall` (geometry viewport).
  * ⌨️"`ctrl`+ `;`" to **show and hide the console**;

    ---

##### 💡 2.Edit: Tele-Pad and Nodes

|<sup>:notebook: notes:</sup>|
|:---|
|You can create nodes from the top menu under `Nodes` submenu. To create a basic **PointNode**, you can also use a short cut:|


  * ⌨️"`P`" key:  a **PointNode** will be created at mouse location.
  * 🖱️`Left mouse button` click or drag empty area: to select a node/nodes.
  * ⌨️"`Delete`" key: delete selected node/nodes.
  * ⌨️"`Ecs`" key: clear selection of node/nodes.

|<sup>:notebook: notes:</sup>|
|:---|
|For each **Telenodes**, a `display flag` indicates whether this node is now rendering at `Tall`. There is only maximum _one_ display flag will be allowed in the telepad node-viewport.|

  * ⌨️"`D`" key: toggle on display, shift `display flag` from one to another.
  * 🖱️`Left mouse button` **double-click on the node** to shift `display flag` from one to another.

|<sup>:notebook: notes:</sup>|
|:---|
|If a **Telenode** is a `editable node` such as **PointNode**, you can manipulate its data. You will be able to `create`/`select`/`transform`/`delete` when entering **Edit Mode**. This mode will lock the `Telepad` which will turn into a red theme and enable editable feartures in `Tall` viewport.|
  * ⌨️"` space `" key: Enter/Exit the **Edit Mode**.
  * ⌨️"`Return ↵`" key: Enter the **Edit Mode**.
  * ⌨️"`Ecs`" key: Exit the **Edit Mode** or clear selection.

    ---
##### 💡 3.Create and Edit Geometry: Points

|<sup>:notebook: notes:</sup>|
|:---|
|<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/pointnode.bmp"> **Point Node** is a `editable node`, when one **Point Node** is seleted and it has been entered **Edit Mode**, you can create points, delete points, move points. However, if this node **already had an input, you won't be able to enter edit mode**; this **Point Node** will behave as a _'Point Relay'_, which functions as a relay object passing the same point data from upper stream. |

  * 🖱️`Left mouse button`: <ins>**double-click**</ins> to **create points**.    &larr;`tall`
  * 🖱️`Left mouse button`: <ins>**single-click and drag**</ins> to **move points**.    &larr;`tall`
  * ⌨️"`Ctrl`+`Z`" keys(or undo in menu): **delete** last created point.    &larr;`tall`
  * ⌨️"`X`" key: toggle on/off **Grid Snap**.    &larr;`tall`


##### 💡 4.Creative: Tele-Nodes Dictionary

|<sup>:notebook: notes:</sup>|
|:---|
| You can create all the node from the menu tab `menu`&rarr;`Nodes`&rarr;`Point Node ...`. The current version which is `v.0.2.4` has very basic node category. They are listed down below. |
  * **<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/pointnode.bmp"> Point Node** creates points in the tall viewport. Point data will be stored in this node.
  * **<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/mergenode.bmp"> Merge Node** Theoretically, merge node can merge any node type's outputs, however here is a bug not yet fixed in `v0.2.4` of teletall. It will not crash merging points, however if merging different types or other types more than 2 entries, the program will crash. If you do have the solution, please comment below in the issue section.
  * **<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/linenode.bmp"> Line Node** Takes 2 inputs `A` & `B` entries, both should be point type. The ideal design is a "Long List" solution, that a shorter list of points will repeat its last item and link to the remained points in the longer list. However, too much amount of point data will also crash so how. This issue is not yet fixed in `v0.2.4`. 
  * **<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/polylinenode.bmp"> Polyline Node** interpolate a group of points into polyline. One input allowed.
  * **<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/curvenode.bmp"> Curve Node** interpolate a group of points into cubic b-spline curve. One input allowed.
***