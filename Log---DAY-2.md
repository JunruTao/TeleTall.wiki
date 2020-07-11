#### { <ins>7/10/2020</ins> } : Prepare SDL_image on Windows
 **[3:07 AM]** Some late night updates with loading `SDL_image.h`header/ `-lSDL2_image`lib. The package should be found automatically by the file `FindSDL2_image.cmake` under `${ProjectDir}/cmake/`.But still it took me a long time figuring out how to link the library, first thing I did was find the proper cmake list settup:

 * OLD VERSION


<sub><s>`cmake_minimum_required(VERSION 3.7)`</s></sub>
<sub><s> `add_definitions(-std=c++17)`</s></sub> 
<sub><s>`set(CXX_FLAGS "-Wall")`</s></sub> 
<sub><s>`set(CMAKE_CXX_FLAGS, "${CXX_FLAGS}")`</s></sub> 
<sub><s>`project(SDL2Test)`</s></sub> 
<sub><s>`set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_SOURCE_DIR}/cmake/")`</s></sub> 
<sub><s>`find_package(SDL2 REQUIRED)`</s></sub> 
<sub><s>`include_directories(${SDL2_INCLUDE_DIRS} source header)`</s></sub> 
<sub><s>`add_executable(game source/main.cpp)`</s></sub> 
<sub><s>`string(STRIP ${SDL2_LIBRARIES} SDL2_LIBRARIES)`</s> </sub>
<sub><s>`target_link_libraries(game ${SDL2_LIBRARIES} -lmingw32 -lSDL2main -lSDL2)`</s></sub> 

 * NEW VERSION
```cmake
#.....Same as before
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_SOURCE_DIR}/cmake/") #---new

find_package(SDL2 REQUIRED)
find_package(SDL2_image REQUIRED) #---new

include_directories(${SDL2_INCLUDE_DIRS} ${SDL2_IMAGE_INCLUDE_DIR} source header)#---new
add_executable(game source/main.cpp)

string(STRIP ${SDL2_LIBRARIES} SDL2_LIBRARIES )

TARGET_LINK_LIBRARIES(game ${SDL2_LIBRARIES} ${SDL2_IMAGE_LIBRARIES} -lmingw32 -lSDL2main -lSDL2 -lSDL2_image)#---new
```

where I have marked new in this list are modifed arguments. However, even though the linking status from cmake says the package was found, however the compiler still telling undefined-functions(not linked). I've tried different ways this however magically worked: 
* **Extract** the `i686-w64-mingw32` **64bit*** version **instead of 32bit** from the dev-kit package `SDL2_image-devel-2.0.5-mingw.tar.gz` place under the MinGW directory.

Now the compilation is successful, and using a example code I successfully loaded a `.png` file into the program using this SDL_image library.\

