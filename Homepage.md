# Miter Box

Welcome to the documentation for Miter Box.  <br />
MB is a set of tools designed to make accurate polymodelling quicker and easier.

## Tools
***
### Align Edge

#### Mode: Slide
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/MiterBox%20-%20Align%20Edge%20-%20Slide.gif) <br />

Makes the selected edge parallel to the active edge. <br />
In the default mode (Slide) the vertex closest to the mouse will slide along one of its connected edges to make it parallel. <br />

The connected edge that is most in line with the mouse cursor will be used to slide the vertex. <br />
In the situation that no valid parallel edge can be found this way, the drawn edges will turn red and the UI will also reflect this.
 <br />
 <br />
#### Mode: Absolute
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/MiterBox%20-%20Align%20Edge%20-%20Absolute%20Length%20Modes.gif) <br />

Pressing V will toggle between the Slide and Absolute modes.
In Absolute mode, the selected edge is made parallel to the active edge, while retaining its length.
It does not take into account any of the connected geometry.
 <br />
 <br />
![](https://github.com/JohnKazucki/JD-Miter-Box/blob/main/git_resources/MiterBox%20-%20Align%20Edge%20-%20Flip%20direction.gif) <br />
In certain cases while using Absolute mode, you may need to flip the direction in which the edge is made parallel. <br />
This is done by pressing F.