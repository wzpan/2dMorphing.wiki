Welcome to the 2dMorphing wiki!

## On How to Create Input Files

The `.XY` files are mesh files indicating the mesh. You can specify some points to construct a mesh manually with help of graphical tools like Photoshop. See the format of mesh file:

* File Format for MESH image: 
* two integers to specify width and height, followed by float data for x-coordinates, followed by float data for y-coordinates. 

You can firstly create a `.BW` file, see how the contents look like. That will help you create a mesh file.

To get the `.BW` files, you will firstly need to get a `.rgb` file. A convenient way to have one is converting from other formats via [ImageMagicK](www.imagemagick.org). e.g.

``` sh
convert -compress none a.png out.rgb
```