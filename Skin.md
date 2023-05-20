### Marching Cubes but good this time

In theory, I have done this before and therefore this time I will do it better.

## Goals
* No holes. Last time there was the occasional hole in my skin.
* Fast generation. It took far too long to generate the skin last time, this time I will optimise it, or at least have it runing in coroutines with a loading bar so it doesn't feel like the software has stalled.
* Smoother mesh. My previous effort was too blocky, I want the mesh to look smooth and seamless

### Process

[My previous attempt.](https://printinglines.weebly.com/agediary/category/all/2)

To test this initially I shall start with two points and use marching squares to hopefully draw the peanut shape of them intersecting.
[In my project report](https://printinglines.weebly.com/agediary/summary) from doing this before I started by  creating a grid of points encompassing the creature then using these to generate the skin.

There are 15 possible forms a cube can take in marching cubes. I shall be storing the points for all these and how to render their mesh and making a script (MarchingCubes.cs) that will take a set of points and return data needed for the mesh.
![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a7/MarchingCubes.svg/1920px-MarchingCubes.svg.png)
[Source](https://en.wikipedia.org/wiki/Marching_cubes#/media/File:MarchingCubes.svg)

It is imperative I remember that these will also need to work in their rotated forms.
