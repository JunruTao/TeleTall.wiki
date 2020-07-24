:radio_button: &larr;- - - - :bookmark_tabs:
* #### DAY 14 { <ins>7/22/2020</ins> } : Node Connector and B-Spline Curve

Made Node connectors working. The Nodes owns connectors. So when dragging a node connector, a connection curve is created in Telepad. When dragging the connector, the selection will be disabled and lock the mode as TELE_LOCKED. 

The node connector draws a circular dot which is hard coded by drawing lines to make a dot.

The Draw curve function is under teletall_graphics.h, which you can draw a polyline or a B-spline depends on the degree you set. (1 is polyline, 3 is b-spline)