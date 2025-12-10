202304031630
Tags: [[Case]] WIth [[Push-Pull]]
#### Question 
[](https://blender.stackexchange.com/posts/213940/timeline)

Animation of what i mean with that title

[![enter image description here](https://i.stack.imgur.com/CWZay.gif)](https://i.stack.imgur.com/CWZay.gif)

[https://youtu.be/akbRkCu_t4o](https://youtu.be/akbRkCu_t4o)

I tried the origins only but that didnt work at all.

Please only 2.8 solutions so that it becomes easier to everyone to understand it.
#### Solution
If I understand correctly, you want to move the selection of vertices in opposite directions on the X axis without deforming the scale, right? If so, do it like this ...

---

1.  In Edit Mode, select the vertices.

[![enter image description here](https://i.stack.imgur.com/tIHAQ.jpg)](https://i.stack.imgur.com/tIHAQ.jpg)

2.  In the Sidebar, select the Push / Pull tool.
    
3.  In the Header, in Drag, choose Tweak to activate the tool's gizmo.
    
4.  In the Header, in Transform Pivot Point, choose Individual Origins.
    

[![enter image description here](https://i.stack.imgur.com/7Qurb.jpg)](https://i.stack.imgur.com/7Qurb.jpg)

---

Then just drag the gizmo. The vertices will move without deforming the scale.

[![enter image description here](https://i.stack.imgur.com/2t8SY.gif)](https://i.stack.imgur.com/2t8SY.gif)






