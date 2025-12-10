[[Render]]
[[Alpha_Channel]]


Ok I solved it!

- (if you want the alpha channel and a file format that you can directly import into Davinci Resolve. Also plays on windows media player)  
    Blender 4.1.1:  
    file format = ffmpeg Video  
    Container = Matroska  
    Video codec = WebM/vp9

DaVinci resolve V18.6 can smoothly read this - including the alpha channel.  
Results in a fairly compressed file.  
Good grief!


In professional environments it is (by far) most common to render to image sequences. Hard drive storage is cheap. I’m not saying this is the best way for all users or scenarios.

There are numerous advantages for rendering to 16-bit EXR sequences:  
-Easier to review results w/out waiting to complete rendering entire animation  
-Better Support for extra passes (depth, AO, spec etc)  
-Support for Cryptomatte for creating multiple masks  
-Better color depth for more flexible grading in post  
-Better support for color management (AGX, Aces, etc)  
-More control of rendering parts (or re-rendering parts) of an animation  
-Nothing lost if render is interrupted or w/crash

DWAA is recommended compression choice for EXR sequences.

Final note: there’s no law saying once you’ve completed a final graded video that you must save your image sequences.