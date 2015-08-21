Welcome to the 2dMorphing wiki!

## On How to Create Input Files

2DMorphing requires two kinds of image files:

1. BW image.
2. Mesh file, *a.k.a.* `.XY` file.  

### BW image

To get the `.BW` files, you will firstly need to get a `.rgb` file. A convenient way to have one is converting from other formats via [ImageMagicK](www.imagemagick.org). e.g.

``` sh
convert -compress none a.png out.rgb
```
### Mesh file

You can specify some points to construct a mesh manually with help of graphical tools like Photoshop. See [the format of mesh file](https://github.com/wzpan/2dMorphing/blob/36b821d5c9eedbd24c55a4f18435137eae79f516/util.h#L25):

> two integers to specify width and height, followed by float data for x-coordinates, followed by float data for y-coordinates. 

You can firstly create a `.BW` file, see how the contents look like. That will help you create a mesh file.

