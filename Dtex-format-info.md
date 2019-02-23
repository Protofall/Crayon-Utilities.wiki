When making my DtexToRGBA8888 converter, there were some pieces of information that were hard for me to understand or just incorrect.

* Twiddling a texture changes the tixel order such that its more efficient to draw the texture because memory jumps are generally shorter. Basically the texels are re-arranged into a weird "backwards-N" shape.

![](https://cdn.discordapp.com/attachments/537283154873024539/548722330285899781/unknown.png)

* Compressed textures can be rectangular and **MUST** be twiddled
* Compressed textures have two components. The code-book (Which is always 2KB) and the body (Which is `width * height / 2 / 2 / (16/bpp)` if that makes sense). The code-book contains 256 lots of 64-bit texel entries, this contains 4 pixels for 16bpp, 8 for 8bpp and 16 for 4bpp. Each entry is a n-by-m texel-collection (n and m depend on bpp) and compression is achieved when multiple body entries refer to the same code-book entry. Each body entry is an index for one of the entries of the code-book.
* To understand how the twiddling and compression effects work together, think of it this way. Each code-book entry (texel-collection) is twiddled, so if we have 16bpp with 4 entries (0, 1, 2, 3) the real order is (0, 2, 1, 3). The body entries are also twiddled by texel-collection
* You can also compress paletted textures, but its abit confusing
* Mipmap textures **MUST** be square
* Strided textures have a width thats a multiple of 32, but the height is still a power of two (Note strided textures are less efficient to draw)
* YUV422 format represents pairs of texels. Each pair of texels is in the format of `y0 u y1 v` Where `y0 u` is kind of treated like 1 texel and `y1 v` is another. This is important to remember when twiddling