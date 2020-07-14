
:radio_button: &larr;- - - - :bookmark_tabs:
* #### DAY 5 { <ins>7/13/2020</ins> } : Fully functional 2 viewports
**[00:52 AM] Update:** 
| | Achivements  |
|---|---|
|1.| mid-slider drawing update, added some graphic character
|2.| introducing JUTA(from another repo of mine) `JUTA_math.h` and basic geometry definitions `JUTA_geometry.h`. Only `Point2D` type but with function such as `GetLenght` `Translate` and operator overloading.|
|3.|Fully functional panning, each viewports has it own origin. using `Point2D` struct, and transformed by the mouse hold and drag events. test it out: 🖱️`Left mouse button` you can drag the view-split-slider, and 🖱️`Right mouse button` to pan around both viewports. finally, hit `H`key you can `"home"`the viewport back to origin.| 
|4.|Moved basic drawing functions to `teletall_graphics.h` header file such as creating a cross and drawing the grid. The draw grid function basically takes an origin and view bound and only draws the lines in the viewport no matter how far way the origin is.
|5. | Resizable window, the viewport will maintain its original scale and the origin does the same!!! The ui elements will automatically fit.
|6.| Bump up the frame rate to 60fps is a lot more better interativity. 

> build test:
> <img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.markdown.images/20200713_teletall_viewport.gif"/>


|<sub>_topics_</sub> | _Other Updates:_  |
|:---:|---|
|<sub>00:50AM</sub>||
| **SDL2**| included SDL_image - linked successfully|
|| included SDL_ttf - linked successfully, added file under `'${ProjectDir}/cmake/'`a cmake file `FindSDL2_ttf.cmake` for find package function. |
|<sub>4:30PM</sub>||
|**CMake**| Update `CMakeLists.txt` using a foreach loop to **search all the sub-directories to find all `.cpp` and `.h`** as follow:   |
|-| `file(GLOB_RECURSE TELETALL_PROJECT_SOURCES "source/*.cpp")`|
|-|`file(GLOB_RECURSE TELETALL_PROJECT_HEADERS "source/*.h")`|
|-|`set(TELETALL_INCLUDE_DIRS "")`|
|-|`foreach(_headerFile ${TELETALL_PROJECT_HEADERS})`|
|-|- - - `get_filename_component(_dir ${_headerFile} PATH)`|
|-|- - - `list (APPEND TELETALL_INCLUDE_DIRS ${_dir})`|
|-|`endforeach(_headerFile ${TELETALL_PROJECT_HEADERS})`|
|-|`list(REMOVE_DUPLICATES TELETALL_INCLUDE_DIRS)`|
|-|`add_executable(teletall ${TELETALL_PROJECT_SOURCES})`|
|-|`target_include_directories(teletall PRIVATE ${TELETALL_INCLUDE_DIRS})`|




