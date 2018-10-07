### NAME: HIMA BINDU VATSAVAYI
### CLASS ID:28

### PARTNER NAME: A.APOORVA GEETANJALI
### CLASS ID:1

### Objective :
To Implement Drag, Drop, Zoomable, Collapsible Tree with auto-sizing to a tree layout using D3js.

### APPROACH: 
For zoom functionality, add zoom listener to the SVG and write zoom handler code in that listener. For Collapsible functionality, added a click method to the node on click method and handle the collapsible code in that method. For drag and drop functionality, add drag listener method to the node and handle both drag and drop code.

### Modules :
Tree layout.

### SOURCE CODE: 
https://github.com/himabindu08/ICP7/tree/master/Web_Lesson7

### SCREENSHOTS:

1. Home page
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/home.PNG)

2. Zoomed In
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/zoom.PNG)

3 Zoom out
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/zoomout.PNG)

4 Collapse
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/collapse.PNG)

5 Drag and drop
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/dragdrop.png)
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/draganddrop.PNG)

### CODE EXPLAINATION:
### ZOOM:
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/code_zoom.PNG)

we created zoomListener and added to SVG. In the zoomListener, zoom function which will call on the zoom of SVG. In zoom method, translate is taken and scale and apply to the transform.

### COLLAPSE AND EXPAND:
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/code_collapse.PNG)

Collapse and expand are methods which are implicitly applied by d3. In the collapse method, the children of the current node are removed and they are stored in the children variable. In the expand method, they are again removed from children and assign them back to children.

### DRAG AND DROP:
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/code_drag1.PNG)
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/code_drag2.PNG)
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/code_drag3.PNG)
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/code_drag4.PNG)
![](https://github.com/himabindu08/ICP7/blob/master/Web_Lesson7/images/code_drag5.PNG)

 dragListener is added to the node. In dragListener, dragstart, drag and dragend listener are present. In dragstart, we are checking the dragging node is root or not if the node is root then we are returning. if no root then we are setting the dragStarted to true after that we are taking the nodes of the current node.In on drag method, the node is checked for root or not. If it is root then it will return. Else it will check the dragStarted or not. If started then this is assigned this to domNode and then it will call the initiateDrag method. In the initiateDrag method, a ghost circle os created which will be a temporary circle for dragging. If the current node has links then all the links are removed. After that  mouse movements are tracked and updated those movements 

  In the dragend method, the selected node is checked for true or not. If the selected node is true, then it took the index of the dragging Node from its previous parent. If the index is greater than -1, then I remove the node from its previous parent. Then it is checking the selectedNode children is not undefined and push the dragging node to selectedNode children. After this, the endDrag method is called. In the endDrag method, e the selected node is made to null and then  ghost circle is made to the normal node and bind the mouse events. After that, the updateTempConnector() is called, this time it will remove the temporary links of the ghost circle. Then if the draggingNode is not null  update method is called to reload the svg.
 







