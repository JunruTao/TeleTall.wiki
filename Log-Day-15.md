:radio_button: &larr;- - - - :bookmark_tabs:
* #### DAY 15 { <ins>7/23/2020</ins> } : Delete node / Anti-aliased curve / Edit Mode / Display Flag
**[3:12 PM] fixed a bug of columnmenu, new: Edit-Mode, display flag**
1. There was small bug with submenus, the mouse panel detection was really working all the time. I realised a simple solution is solve it down to the button level, so that if any button is not at FREE state, then it is definitely on the menu. Simple, the panels are not jumping randomly now;

2. **Important feature 1:** **Edit Mode**. if a node only is selected, and the node type is editable like `PointNode`, by hitting `space` or `return`keys you can lock Teletall into `Edit Mode` where you will be able to create points, select, move,delete points in `Tall` viewport. The other nodes will be locked. So If finished editing, you can hit `space` bar again or hit `esc` key to exit edit mode.

3. **Important feature 2: Display Flag**. This is the feature that Houdini nodes have. If a node is on the display flag, the geometry will be renderer in the viewport. Otherwise, won't. The features are when you create your first node, display-flag will be set to this one. If you hit `d` on your keyboard, and another node is selected, the flag will be switched to that node. The rule is<ins> at least and only one node will have `display flag` on. </ins> If you have a group of node selected, and attemp to switch the flag, the `display flag` will be set to the lastest node in the selection. 

<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.markdown.images/20200723Modes_Flags.png">

**[8:20 AM] fixed the bug of text font release**
In this update, fixed the bug of text font release. And now by hitting `delete` key or in the `menu`&rarr;`Edit`&rarr;`Delete`, you can delete a node. In the code, the changes are making all the node connectors shared pointer, and all the nodes are shared pointers are well so they can be passes to Tall to draw the display geos.

In order to get a shadow around the curve, I did a bit of math to do this. So if I have 2 points drawing a line <img src="https://latex.codecogs.com/gif.latex?L%5Clangle%20A%2C%20B%20%5Crangle"> so I can add to each points by a perpendicular vector in 2 directions. So the way to calculate: 

<img src="https://latex.codecogs.com/gif.latex?V%20_%7Bline%5Cbot%20perp%7D%20%3D%20V_%7Bline%7D%20%5Cbegin%7Bbmatrix%7D%20V_x%5C%5CV_y%5C%5C%5Cend%7Bbmatrix%7D%5Cbegin%7Bbmatrix%7D0%20%26%20-1%5C%5C1%20%26%200%5C%5C%5Cend%7Bbmatrix%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%20-V_y%5C%5CV_x%5C%5C%5Cend%7Bbmatrix%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%20-%28B_y%20-%20A_y%29%5C%5C%28B_x%20-%20A_x%29%29%5C%5C%5Cend%7Bbmatrix%7D"> 

Then I can use this vector like this:
 <img src="https://latex.codecogs.com/gif.latex?Lines%20%3D%5Cbegin%7Bcases%7D%20A_%7B%28x%2Cy%29%7D%20%5C%5C%20B_%7B%28x%2Cy%29%7D%5Cend%7Bcases%7D*%20%5Cleft%28%5Cfrac%7B%28V_%7Bline%5Cbot%20perp%7D%29*%20%5CDelta%20shift%20%7D%7B%7C%7CV_line%5Cbot%20perp%7C%7C%7D%20%5Cright%29%20*%20%5Cbegin%7Bcases%7D%201%20%5C%5C%20-1%20%5Cend%7Bcases%7D">

A single line can be offseted in both sides.