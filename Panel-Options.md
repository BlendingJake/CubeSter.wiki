* **Image to Convert**; this is the image that will determine the height of the mesh
* **Load Image**; if the image you want to use isn't currently loaded, then load it through this
* **Skip # Pixels**; this will place a block/point, then skip this number of pixels, then place another block/point and repeat. The purpose is to allow more control of the look of the image and to keep the block/point count in check on high-res images
* **Size Per 100 Blocks/Points**; how much space 100 blocks or points will take up
* **Height Scale**; basically how much the different heights vary, lower number equals less variance
* **Invert Height**; makes white become lowest height not highest
* **Mesh Type**; determines whether the object is made up of many blocks, or of a single plane
* **Material**
    1. **Vertex Colors**; the colors at each point used for each block is directly used for the materials
    2. **UV Map**; the object uses UV maps to color each point
* **Use Original Image Colors?**; determines whether or not a separate images are used for generating the image and coloring the image
    1. **Image To Use For Colors**; use this image to color mesh instead of **Image To Convert**
    2. **Load Color Image**; load a new image to use for **Image To Use For Colors**
* **Advanced Options**
    1. **Random Weights?**; determines whether the RGBA channels are weighted using randomly generated numbers, if not then each channel can be manually adjusted.