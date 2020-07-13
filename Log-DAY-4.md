:radio_button: &larr;- - - - :bookmark_tabs: 
* #### DAY 4 { <ins>7/12/2020</ins> } : Experiments


**[5:13 AM] Update:** 
* Finished UI test.
* Interatively drawing and changing the size of 2 viewpanels (`TelePad` & `Tallwindow`)
* Added changing cursor. (double arrow and cross)
> - Diagram of Program Structure:
    >  <img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.markdown.images/20200712_teletall_ui_slider_test.gif"/>


| | Other Findings with SDL |
| ---- | ---|
|**1.**| The `SDL_LoadBMP` or `IMG_Load`  works from the executable's directory, therefore if I have a `${ProjectDir}/bitmaps/icon_001.bmp` all I need is move the executable file to the directory level. The code will be much simpler `hSurface = SDL_LoadBMP("bitmaps/icon_001.bmp");` done! |
|**2.**| Creating the viewports are quite tricky, basically you have to draw it first then clip the render viewport, however the commands are `set clip rectangle` &rarr;`set color` &rarr; `draw something` &rarr; `disable the clipping`&rarr;`draw on the top without mask`...|
|**3.**| In order to get the proper mouse controls, you have to set a lot of locks(`boolean` toggles) to toggle on and off exitting the scope sort of stuff. quite complicate. because if you don't do that, the device inputs' changes are too fast eventurally generate a lot of random values.
