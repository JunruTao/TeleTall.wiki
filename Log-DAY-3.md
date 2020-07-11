####  { <ins>7/11/2020</ins> } : Experiment with SDL2, Events and Drawings

**[12:00 AM]** More Tests:
  * Played around with Events: rendering a bitmap on the screen and using &larr; &uarr; &darr; &rarr; to move around. Also, combining mouse button events to use mouse right mouse button to drag the object around. 
    > :memo: source code &rarr; repo/.oldtestcode / 02...cpp
    > ...
  * Drawing static lines using `SDL_RenderDrawLine()/..Lines()` function. This script was actually found on the SDL2's wiki
    > :memo: source code &rarr; repo/.oldtestcode / 03...cpp
    > ...
  * Combining both tests using mouse click and drag to draw a line on the screen.This script only does: click and hold, draw the line, then release the mouse, the line vanishes. However it is already a interative app now.
    > :memo: source code &rarr; repo/.oldtestcode / 04...cpp
    > ...
  * I decided to play with these all combined making a CAD like environment where you can draw nurbs and polylines. So I made a new class called `ZCurve` which at the beginning contains 4 points Zig-zagged like a `Z`. Then in `ZCurve -> DrawCurve()` Function, there is a subdiv loop making the curve into small smoothed segments using [Catmull–Clark Subdivision algorithm](https://en.wikipedia.org/wiki/Catmull%E2%80%93Clark_subdivision_surface). I then as long as the `while` loop has 5-20 milliseconds delay, the CUP and GPU won't be really overwhelmed(no delays will burn the GPU, you'll see). In order to make curves stay on the screen, I made a `vector<ZCurve>` container at top level. Here comes the hardest part, it crashed a lot because the loop is too fast so that there are so many ZCurves flowing into this container and overflew the stack. The solution I made was using 2 booleans at the top: 1.`bool hold;` 2.`bool creation;` to lock the real-time curve to stop creating when mouse button is up.(there should be a better way however I have not yet found it). The final app is like this:

    > - Build Test: 
    >  <img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.markdown.images/20200710_md_img2.gif"/>


 you can use key `1` and `3` to toggle around z-polyline or smoothed nurbs curve. 

* :mega: **Project direction:**
Personally I really admire node-based softwares like HoudiniFX, Unreal, Maya's node editor, Grasshopper for Rhino3D etc. I am planning to make an app which has a node editor where you can place and connect nodes. these nodes' connections will run as seperate threads and do simple calculations such as `+`,`-` and `*` based on different input nodes. 

* :mega: **Project Naming:** 
  > . . . .
  > ## :telescope: **_" Tele.Tall. "_** 
  > **_<ins>Teleportational Technology of Anti-Linearity Locator</ins>_** 
  > and nevermind, my name is Tao, that's all

  For this project, my strategy is building the structure very carefully. Make things more generic and abstract(`virtual`&`Template` classes) as possible. So every stages should be tested and use small prototypes to debug the logic. As the same time, enhance the performance using memory management and concurrencies.

**[4:50 PM]** Program Structure Concept:
  > - Build Test: 
    >  <img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.markdown.images/20200711_structure_diagram1.png"/>

In the main entry, the program should stay very clean, context initiation following a common running while loop: `process device input` &rarr; `Update(Tele-Graph Panel & Tall-viewport2D)` &rarr; `render viewports`. The key concept in terms of displaying and interacting with the viewport2D and node-graph panel(`TeleGraph`) is setting a local-world space which has it own (0,0) origin and panning will be applied on top of that translating it into view(pixel) space of the screen.

In terms of the `TeleNodes`, the hierarchy is shown in the diagram above. the key functionalities are `storing data` `pass data` `recieve data` `process data` and nodes will be drawn on the screen and the data that stored on the current seleted node will be send to Viewport2D(`Tall`) to display.

