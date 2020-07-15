:radio_button: &larr;- - - - :bookmark_tabs:
* #### DAY 7 { <ins>7/15/2020</ins> } : Fixing Thread Header/Added Button Class
**[2:35 PM] Update:** New Feature: **"Button"**, **"CAD like Cursor cross"**
> Build Test:
> <img src=".markdown.images/20200715_2added_menu_and_text.png"/>

This task seems answered my previous doubts with `Telecontroller`object's necessity. It is very necessary. The controller parses all the events and pass around and got accessed to all units! easy to read. 

For the logic sake, the hierarchy is like this:
* `Menu Object`<sup>&larr;Events reciever &darr;</sup>
  * `"Sub Menu if any"` <sup>&larr;Events reciever &darr;</sup>
    * `MenuButton Object`  <sup>&larr;Events reciever</sup>
      * `ScreenText Object`



**[2:35 PM] Update:** 
This was a long journey finding a solution fixing loading `<thread>` into my project using Cmake and MinGW-gcc. Apperantly, the header files are not built in in gcc of Mingw32, I've updated my MinGW to the latest version however only thing I can use is `<pthread.h>` and its functions are like &rarr; `pthread_t`, `pthread_create()`(which I have no idea how to use?) and `Sleep()` for `std::this_thread::sleep_for(...)` for only in milliseconds. Not good. Also I've check out `<SDL_threads.h>` and the structure is exacly how `pthread` is(using stuff like `(void*)variable`for passing the function arguments). Not good.

luckly, I found this [meganz/mingw-std-threads](https://github.com/meganz/mingw-std-threads) basically solved my problem. The usage much easier then I thought. The instructions are this:
1. Update your cmake list: 
    * `set(CMAKE_CXX_FLAGS, "${CXX_FLAGS} -std=c++0x -pthread")` 
    * `set(CMAKE_THREAD_PREFER_PTHREAD TRUE)`
    * `set(THREADS_PREFER_PTHREAD_FLAG TRUE)`
    * `find_package(Threads REQUIRED)`
    * `target_include_directories(${ExecutableName} PRIVATE ${TELETALL_INCLUDE_DIRS} Threads::Threads)`
    * `TARGET_LINK_LIBRARIES(..... -lpthread....)`
2. include **mingw-std-threads** folder in your sub directory. 
3. add `#define _WIN32_WINNT 0x0601 #define _WINUSER_` there macros depends on you windows version. you can put Vista or higher, doesnt matter really
4. instread of `#include <thread>` , include `<mingw.thread.h>`!
5. I used some macros to help me build on different systems, like this:
<img src=".markdown.images/20200715thread_solve2.png"> 
**define winuser macros should change to 0**

That's it. I recompiled and added a thread sleep function. It worked!!
