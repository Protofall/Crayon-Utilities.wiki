When making my DtexToRGBA8888 converter, there were some pieces of information that were hard for me to understand or just incorrect.

* Twiddling a texture changes the tixel order such that its more efficient to draw the texture because memory jumps are generally shorter. Basically the texels are re-arranged into a weird "backwards-N" shape.

![](https://cdn.discordapp.com/attachments/537283154873024539/548722330285899781/unknown.png)

* Compressed textures can be rectangular
* Mipmap textures **MUST** be square
* Strided textures have a width thats a multiple of 32, but the height is still a power of two (Note strided textures are less efficient to draw)
* YUV422 format represents pairs of texels. Each pair of texels is in the format of `y0 u y1 v` Where `y0 u` is kind of treated like 1 texel and `y1 v` is another. This is important to remember when twiddling