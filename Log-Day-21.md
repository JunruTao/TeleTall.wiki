:radio_button: &larr;- - - - :bookmark_tabs:
* #### DAY 21 { <ins>7/29/2020</ins> } : Other Nodes:

  * **<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/pointnode.bmp"> Point Node**
  * **<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/mergenode.bmp"> Merge Node**
  * **<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/linenode.bmp"> Line Node**
  * **<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/polylinenode.bmp"> Polyline Node**
  * **<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.package.extra.merge/tltl_node_icon/curvenode.bmp"> Curve Node**

There are some very serious issues with line node and merge node. If there more than 2 input in merge(except points), the program crashes. If there are too many points or streams in line node, it crashes. I realised it might take me a long time to fix. I might have to interogate each procedure including tall window. It's possible something wrong with smart point casting, shared_pointer's owner ship, or needing a condition varible at very top of the program. However, this program had already archieved what I have expected.

<img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.markdown.images/20200729_Nodes.png">