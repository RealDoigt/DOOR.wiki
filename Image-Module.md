# Image Module
As with all other modules, you can access the color module with a simple `import raylib_misc;`, but if you only want the image module, it's `import raylib_misc.images;`. The Image Module is comprised of 4 sub-modules:
* Image (`raylib_misc.images.image`)
* Clickable Image (`raylib_misc.images.clickable`)
* Clickable Image with Delegate (`raylib_misc.images.clickable_delegate`)
* Texture (`raylib_misc.images.texture`)
All of these modules translate and extend raylib images into an object oriented paradigm. Each module contains a single class which itself has multiple methods.
## Image
## Clickable Image
## Clickable Image with Delegate
## Texture
The Texture module contains a class called Tx2d. The name was chosen to prevent conflicts with raylib's Texture type. Textures are usually faster than images because they are stored and drawn by the GPU rather than the CPU. When you initialize a Tx2d, the class will essentially send all the image data to the GPU.

### Fields
Tx2d contains only one field, which is only accessible within the raylib_misc.images module and which is for internal use only.

### Constructors
Tx2d has 3 constructors:
1. `this(string fileName)`
This constructor takes a string which contains the path to an image file.

Usage:
```d
// png is used in this example, but all image formats accepted by raylib are valid.
auto mytexture = new Tx2d("path/to/image.png");
```

2. `this(Img image)`
This constructor takes an Img, a type defined in raylib_misc.images.image.

Usage:
```d
// png is used in this example, but all image formats accepted by raylib are valid.
auto myimage = new Img("path/to/image.png");
auto mytexture = new Tx2d(myimage);
```

3. `this(Image image)`
This constructor takes an Image, a type defined in raylib. raylib's types are considerably lower level and harder to use than the typical raylib_misc class. It is recommended not to use this unless you are transitioning from pure raylib-d to raylib_misc and/or you know what you are doing.

Usage:
```d
// png is used in this example, but all image formats accepted by raylib are valid.
auto myimage = LoadImageFromFile("path/to/image.png");
auto mytexture = new Tx2d(myimage);
```

### Methods

#### update
The update method comes in two flavours:
`void update(Img image)` and `void update(Img image, Rectangle rectangle)`
The former changes the image of the texture on the GPU. The latter also does that in addition to confining the new image data to the dimensions of the rectangle. Do note that the using an image smaller than the rectangle will yield potentially undesirable effects.

The following examples start with this image:
![image](https://github.com/RealDoigt/raylib_misc/assets/57451013/be484117-e959-4cfe-8c13-9285b62c15ce)


Take for example this image that we want to update the original texture with:
![image](https://github.com/RealDoigt/raylib_misc/assets/57451013/3d1a7f10-4c45-42d1-926e-17f06ec483c3)

Now using a smaller rectangle this is what we get: 
![image](https://github.com/RealDoigt/raylib_misc/assets/57451013/fc62c3d6-d68c-425d-9e8b-b6509db61bfa)

Playing with the rectangle's settings should yield various results. The original raylib documentation on this feature is not very explicit as to the purpose of updating with a rectangle, so it is recommended that one be careful and test often when using that variant.

#### generateMipmaps

This method only has one variant: `void generateMipmaps()`.

This method generates mipmaps of the texture on the GPU. It's helpful for reducing aliasing (grainy, overly sharp visual artificats) when the texture is viewed from a rendered from a large distance.

#### setFilter

`void setFilter(int filter)`

This method apply a filter on the texture.

The `filter` parameter can take in any of these values from the `TextureFilter` enum from the `raylib` module:

```d
// Texture parameters: filter mode
// NOTE 1: Filtering considers mipmaps if available in the texture
// NOTE 2: Filter is accordingly set for minification and magnification
enum TextureFilter
{
    TEXTURE_FILTER_POINT = 0, // No filter, just pixel aproximation
    TEXTURE_FILTER_BILINEAR = 1, // Linear filtering
    TEXTURE_FILTER_TRILINEAR = 2, // Trilinear filtering (linear with mipmaps)
    TEXTURE_FILTER_ANISOTROPIC_4X = 3, // Anisotropic filtering 4x
    TEXTURE_FILTER_ANISOTROPIC_8X = 4, // Anisotropic filtering 8x
    TEXTURE_FILTER_ANISOTROPIC_16X = 5 // Anisotropic filtering 16x
}
```
#### setWrap

`void SetWrap(int wrap)`

This method sets the texture wrapping mode. This is controls how the GPU wraps the texture around a model.

The `wrap` parameter can take in one of the following values values from the `TextureWrap` enum from the `raylib` module:

```d
// Texture parameters: wrap mode
enum TextureWrap
{
    TEXTURE_WRAP_REPEAT = 0, // Repeats texture in tiled mode
    TEXTURE_WRAP_CLAMP = 1, // Clamps texture to edge pixel in tiled mode
    TEXTURE_WRAP_MIRROR_REPEAT = 2, // Mirrors and repeats the texture in tiled mode
    TEXTURE_WRAP_MIRROR_CLAMP = 3 // Mirrors and clamps to border the texture in tiled mode
}
```
