:radio_button: &larr;- - - - :bookmark_tabs:
* #### DAY 13 { <ins>7/21/2020</ins> } : Telenode's Classes - <img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/pointnode.bmp"> 'PointNode'

**[10:20 PM] Select/move/group selection solved!!**

So in this update, solved quite a few problems. 
  * How to select a node; 
  * deselect a node;
  * how to select a node and drag around; 
  * how to group select few nodes and drag around;

There is no short cuts, mainly just implementing few boolean lock inside telepad and node class's static field. Here is the build test:

  > build preview: 
  > <img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.markdown.images/20200721_Telenodes_move_drag.gif">


**[00:10 AM] Node's class and PointNode class structured**

  *  made <sup>icon</sup> <img src="
https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/pointnode.bmp"/> **Point Node** class working. you can now:
    * To create a <sup>icon</sup> <img src="
https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/pointnode.bmp"/> **Point Node** by hitting `P` on Telepad, or in the `Top Menu`&rarr;`View`&rarr;`Point Node`to add a node to the Telepad.
  * You can 'frame' the all the node to viewport center by hitting `F`.
  * Here is a preview:
  > build preview: 
  > <img src="
https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.markdown.images/20200721_PointNode.png">

  * There is more:
    * in order to manage the icon resource loading, a **IconManager** is created to manage all the resource. Thus, it is created using a `std::shared_ptr` to be passed around to draw the icons. Inside **IconManager**, the textures are stored in a `std::map<std::string, SDL_Texture>`. Everytime querying or requesting to draw, all the nodes need is passing a string to the shared manager pointer. 
    * In telepad, a **Node Pool**, made of `std::vector<std::unique_ptr<Node>>` is created so that all type of nodes are being stored here, they can create update, draw, simulate and delete.

