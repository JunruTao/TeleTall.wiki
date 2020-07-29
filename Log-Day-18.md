:radio_button: &larr;- - - - :bookmark_tabs:
* #### DAY 18 { <ins>7/26/2020</ins> } : Features
**[10:20 AM] addings and issues**
  1. planning on creating a worker thread in Telepad, idea diagrams:

  <img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.markdown.images/20200726_node_process_threadmodel_idea2.png">

  <img src="https://raw.githubusercontent.com/JunruTao/Udacity.Cpp.Capstone.Project/master/.markdown.images/20200726_node_process_threadmodel_idea1.png">

  2. added a new feature. All nodes now will have a unique name. with a unique name generator function in Node class.

  3. <s>**issue** unsolved: when deleting a outputing node. the reciever will still drawing the connections without any reason.</s> 
  
  [ 3 ] **solved✔️** by checking the unique name is still in the namepool. quite expensive though however because of using shared_pointers this problem can not be solved by resetting deleted node. somehow it leads to issues that inputs still holding the data of upper connector.

-----