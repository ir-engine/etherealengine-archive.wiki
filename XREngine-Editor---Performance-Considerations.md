### Performance Considerations when making a scene for the web.
When making a scene for XREngine there are several performance considerations you should be mindful of.

* Keep texture size for your scene at or below `1024 x 1024` pixels.
* The size of your textures must be in a power of two for mipmapping. For Example: `64 x 64` `128 x 128` `256 x 256` `512 x 512` or `1024 x 1024`.
* If it is a distant object that wont be seen up close give it a texture size such as `512 x 512` or lower depending on distance.
* Keep your triangle count below 100k per object if possible.
* If you can use a [Texture Atlas](http://wiki.polycount.com/wiki/Texture_atlas). This will greatly reduce the amount of draw calls for larger scenes.
* Make use of LoDs (Level of Detail) for distant objects.